# DAW (Driver Attention Warning) — "Consider Taking a Break" on the Carnival HEV

**Status: measured (20 rlogs). The popup has never been captured on this car, and the
unit cannot block the message that requests it. Evidence and verdict below.**

## 1. The problem

The 2025 Carnival HEV's own DAW pops "Consider Taking a Break" on the cluster when it
decides the driver is inattentive. This is *the car's* system, not openpilot's driver
monitoring. On MY2025+ cars the menu toggle only covers LVDA (leading-vehicle departure);
the break recommendation cannot be turned off (owner reports + Kia's US manual lists only
LVDA as a DAW setting).

## 2. Where the message actually comes from (measured)

`FR_CMR_01_10ms` = **0x11A**, 16 bytes, **100 Hz**, transmitter `FR_CMR` (front camera),
received on **panda bus 1** — every frame, every route.

| Signal | Bits | Measured on this car (20 rlogs, ~20 min driving) |
|---|---|---|
| `FR_CMR_Crc1Val` | 0-15 | bytes 0-1. Validates 100 % (500/500) with opendbc's own `hkg_can_fd_checksum(0x11A, …)` |
| `FR_CMR_AlvCnt1Val` | 16-23 | byte 2. **+1 every frame**, wraps 0→255 (499/499) |
| `DAW_OptUsmSta` | 52-54 | **0** in every frame ("None DAW Option (Default)") — camera never reports a DAW On/Off option |
| `DAW_SysSta` | 55-58 | 5 or 4 (one route 3); **15 = System Fail** in 5 of 20 routes |
| `DAW_WrnMsgSta` | 59-61 | **0 in all ~119 000 frames of all 20 routes.** 1 = "Rest Recommend Warning" (the popup) — never observed |
| `DAW_TimeRstReq` | 62-63 | 0 always |
| `DAW_SnstvtyModRetVal` | 64-66 | 0 (Default) always |
| `DAW_LVDA_OptUsmSta` | 50-51 | 2 ("On") — LVDA is the only DAW-family setting this car reports |

Request path = **camera → 0x11A → cluster**. That field is what would have to be
suppressed *if* it could be suppressed.

### The cluster-HMI sibling

`CCNC_0x161` (0x161) and `CCNC_0x162` (0x162), 20 Hz, also present on bus 1:

- `ALERTS_2` (0x161 bits 134-138) = **0 in all 20 routes** (5 = `CONSIDER_TAKING_A_BREAK`).
- `DAW_ICON` (0x161 bit 240) = 1 (ORANGE) and `FAULT_DAW` (0x162 bit 225) = 1
  ("CHECK_INATTENTIVE_DRIVING_WARNING_SYSTEM") **in exactly the 5 routes where
  `DAW_SysSta` hit 15**, and 0 in the other 15.

## 3. The wiring — why "block" is impossible (measured)

The panda (`cuatro`, comma 4) has `PANDA_CAN_CNT == 3` and all three ports are committed:

| panda bus | what the harness makes it | addresses | forwarded (`totalFwdCnt`) |
|---|---|---|---|
| 0 + 2 | **camera ↔ ADAS-ECU private link, cut in two — the panda is the only bridge** | 72 | 0.7 M – 1.76 M frames per route |
| 1 | **the car's E-CAN, tapped** | 197 | **0** in every route |

- bus 0/2 segment carries `0x100`, `0x110 LKAS_ALT`, `CAM_0x362`, `0x236`–`0x248`,
  `0x360`–`0x366`, `0x3A7`–`0x3D4` — the private camera↔ADAS link openpilot impersonates
  (`0x110` at 100 Hz + `0x362` at 20 Hz are the only TX today).
- bus 1 carries `0x045 GEAR`, `0x0A0 WHEEL_SPEEDS`, `0x0EA MDPS`, `0x11A`, `0x125`,
  `0x12A LFA`, `0x161`/`0x162`, `0x1A0 SCC_CONTROL`, `0x1B5 FR_CMR_03_50ms`,
  `0x4D8 CLUSTER_INFO`, … — the camera and the cluster are **both nodes on this bus**.
- `safety.h:get_fwd_bus()` maps **0 ↔ 2 only**; bus 1 can never be forwarded or blocked.
- TX today is bus 0 only. Nothing is transmitted on bus 1.
- `safetyParam 178` = 2 (HYBRID_GAS) + 16 (CANFD_LKA_STEER_MSG) + 32 (CANFD_ALT_BUTTONS)
  + 128 (CANFD_LKA_STEER_MSG_ALT). No LONG (4), no CCNC (1024). `0x11A` is **not** in the
  TX whitelist.

## 4. Verdict

**Blocking is not possible on this wiring.** The panda is not in series with the camera's
E-CAN: 0x11A goes camera → cluster directly, so anything the panda transmits on bus 1 is a
second copy, never a replacement. Same reason the longitudinal "suppress stock SCC on
bus 1" path is stuck.

**Replacing is possible only as a same-ID duplicate TX.** Fields, CRC and alive counter
are all known, so a `CANPacker` build of `FR_CMR_01_10ms` with `DAW_WrnMsgSta` forced to 0
would be a *valid* frame — but this is exactly the mechanism the reverted CCNC render used
on 0x161/0x162 (`357c32d2b`: *"collides with the ADAS ECU's own transmission … causes
cluster flicker and garbled popups"*). The camera keeps sending its own 0x11A with its own
+1 alive counter, so the cluster would see two interleaved counter sequences (200 Hz
total). A TX whitelist entry **plus a panda firmware rebuild** would be required to even
try it.

**A real block needs hardware**: put the camera's E-CAN pair in series with a CAN
interface (a second panda / red panda / interceptor-class box at the camera connector).
Not possible with all three panda buses already spent on the private-link split + the
E-CAN tap.

## 5. Open observation — the car's DAW faulting out

5 of 20 routes — all from one morning trip (07:23–08:14) — show the car's DAW in
`System Fail` (15) with `FAULT_DAW = 1` and `DAW_ICON` orange for long stretches,
flickering in and out of level 5 every few seconds. The other 15 routes never do. In
`route9` the switch to 15 landed within ~2 s of openpilot `latActive` going 0 → 100 %,
but `newseg4`–`newseg8`, `ccd*` and `bsm*` ran `latActive` 100 % for whole routes with
`DAW_SysSta` 4–5 and no fault — engagement is not a sufficient cause. Could be windshield
visibility (morning) or a camera-side condition. Unresolved; worth a look when the popup
capture happens.

## 6. Prior art that does not transfer

sunnypilot forum thread 444 (2023–2025 Palisade / Telluride), `pal23sp` fork:

```python
# msg_364 contains the driver attention warning status level and alert
if msg_364["DAW_Warning"] == 1:
    msg_364["DAW_Warning"] = 0
```

That is `ALERTS_364` = **0x16C** on a mixed CAN/CAN-FD platform with its own DBC (the
Palisade does not use `hyundai_canfd.dbc`). The Carnival has no 0x16C. Their known side
effect: forcing `DAW_SysSta = 5` hid the DAW menu and killed LVDA.

## 7. What is still missing

A route where the popup actually fires (VALIDATION Drive 5). With it we can confirm which
candidate — `0x11A.DAW_WrnMsgSta = 1` or `0x161.ALERTS_2 = 5` — draws the message and what
the cluster does with it. No code needed for that capture: all CAN is in the rlog, decode
offline with `hyundai_canfd_generated`.

## References

- Kia Carnival owner's manual, Driver Attention Warning: break suggestion suppressed for
  the first 10 minutes / 10 minutes after the last suggestion; attention level 1–5.
- sunnypilot forum: `/t/2023-2025-hyundai-palisade-kia-telluride/444` (DAW suppression
  snippet, Palisade-DBC caveat), `/t/adas-driving-ecu-interceptor-now-on-sale-formerly-escc-for-can-fd/390`
  (interceptor = ADAS-ECU-side cut; Carrot Pilot HDA2 repin: bus 0/2 = ECAN, bus 1 = ACAN).
- `/r/kiacarnivals` "Consider Taking a Break warning" — dealer/corporate confirm the
  MY2025+ reflection cannot be disabled.
