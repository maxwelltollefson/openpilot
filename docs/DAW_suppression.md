# DAW (Driver Attention Warning) — "Consider Taking a Break" on the Carnival HEV

**Status: CAPTURED and decoded frame-by-frame. The request is the camera's; the cluster
text is the ADAS ECU echoing it 0.1 s later. The unit cannot block it; the ADAS Driving
ECU Interceptor sits in series with the message that carries the text.**

## 1. The problem

The 2025 Carnival HEV's own DAW pops "Consider Taking a Break" on the cluster when the
attention level bottoms out. This is *the car's* system, not openpilot's driver monitoring.
On MY2025+ cars the menu toggle only covers LVDA; the break recommendation cannot be
turned off (owner reports + Kia's US manual lists only LVDA as a DAW setting).

## 2. The captured popup (route `01e8c55a8200bc9f|0000006d--5c1d2a3541`, seg 4 + seg 10)

Two pops in one drive. Identical signature both times:

| when | 0x11A (camera, 100 Hz) | 0x161 (cluster HMI, 20 Hz) |
|---|---|---|
| before | `DAW_SysSta` has walked down to **1** (lowest) | `ALERTS_2` = 0, `DAW_ICON` = 0 |
| alert start | single frame: `DAW_SysSta` 1 → **6**, `DAW_WrnMsgSta` 0 → **1** | 0.09 s (seg 4) / 0.13 s (seg 10) later: `ALERTS_2` 0 → **5** (CONSIDER_TAKING_A_BREAK), `SOUNDS_2` 0 → **3**, `DAW_ICON` 0 → **1** |
| duration | **4.00 s** | same 4.00 s, clears 0.07–0.09 s after the camera drops it |
| after | `DAW_SysSta` back to 1, `DAW_WrnMsgSta` 0 | `ALERTS_2` 0, `SOUNDS_2` 0, `DAW_ICON` 0 |

- `DAW_SysSta` reached 1 **20.8 s before** the alert in seg 4 and only 0.8 s before in seg 10
  — the level-1 dwell is not fixed.
- Level by segment across the route (13 rlog segments): `5 5 5 5` → seg 4 `1` (**pop**) →
  `2` → `1` → `2/3` → `1` → `1` → seg 10 `1` (**pop**) → `1` → `1`. It drops from 5 to 1
  inside seg 4 and never recovers to 5 for the rest of the drive.
- The two pops are **44.7 min apart** (logMonoTime), i.e. the manual's minimum gap between
  suggestions is being respected.
- `CCNC_0x162`: **every** `FAULT_*` (incl. `FAULT_DAW`) stayed 0 through both — this is the
  real alert, not the "System Fail" state seen in 5 of the earlier routes.
- `DAW_TimeRstReq` stays 0; `DAW_OptUsmSta` 0; `DAW_LVDA_OptUsmSta` 2; HBA untouched
  (`HBA_SysSta` 2, `HBA_OptUsmSta` 2); `FCA_Equip_MFC` 4.
- Nothing else on the cluster changed during the popup: `SETSPEED` 3, `SETSPEED_SPEED` 60,
  `TARGET` 1, `TARGET_DISTANCE` 27.3 m, `LANELINE_LEFT/RIGHT` 2, `LKA_ICON` 4.
- openpilot was engaged the whole time (`latActive` 100 %, ~59 mph) and transmitted only
  `0x110` LKAS_ALT + `0x362` — nothing DAW-related.
- The "level 1 → 6" walk matches the Palisade/Telluride reverse-engineering exactly.

## 3. Where the message comes from

`FR_CMR_01_10ms` = **0x11A**, 16 B, **100 Hz**, transmitter `FR_CMR` (front camera), on
**panda bus 1**.

| Signal | Bits | Notes |
|---|---|---|
| `FR_CMR_Crc1Val` | 0-15 | bytes 0-1; validates with opendbc `hkg_can_fd_checksum(0x11A, d)` |
| `FR_CMR_AlvCnt1Val` | 16-23 | byte 2; **+1 every frame**, 0-255 |
| `DAW_OptUsmSta` | 52-54 | 0 always ("None DAW Option (Default)") — no On/Off option is reported |
| `DAW_SysSta` | 55-58 | 5 best … 1 lowest; **6** during the alert; 15 = System Fail |
| `DAW_WrnMsgSta` | 59-61 | 0 none, **1 = Rest Recommend**, 2 = hands-off TMS |
| `DAW_TimeRstReq` | 62-63 | 0 in every capture |
| `DAW_SnstvtyModRetVal` | 64-66 | 0 (Default) always |
| `DAW_LVDA_OptUsmSta` | 50-51 | 2 ("On") — LVDA is the only DAW-family setting this car reports |

Request path = **camera → 0x11A → (ADAS ECU) → 0x161 ALERTS_2 → cluster**.

## 4. The wiring — why the unit cannot block it

The panda (`cuatro`, comma 4) has `PANDA_CAN_CNT == 3` and all three ports are committed:

| panda bus | what the harness makes it | addresses | forwarded (`totalFwdCnt`) |
|---|---|---|---|
| 0 + 2 | **camera ↔ ADAS-ECU private link, cut in two — the panda is the only bridge** | 72 | 0.7 M – 1.76 M per route |
| 1 | **the car's E-CAN, tapped** | 197 | **0** in every route |

- 0x11A, 0x161, 0x162, 0x1A0, 0x12A, 0x0EA, 0x4D8 CLUSTER_INFO all live on bus 1. Camera
  and cluster are both nodes on it.
- `safety.h:get_fwd_bus()` maps **0 ↔ 2 only**; bus 1 can never be forwarded or blocked.
- `0x11A` is not in the TX whitelist (`safetyParam 178` = 2 HYBRID_GAS + 16 LKA_STEER_MSG +
  32 ALT_BUTTONS + 128 LKA_STEER_MSG_ALT; no LONG, no CCNC).

## 5. Verdict

- **Block: impossible on this wiring.** Duplicating `0x11A` is the only software move and it
  is the mechanism that got the CCNC render reverted (`357c32d2b`: cluster flicker + garbled
  popups) — the camera's own +1 alive counter keeps arriving.
- **The cluster text is the ADAS ECU's `0x161`** (`ALERTS_2` 5 / `SOUNDS_2` 3 / `DAW_ICON` 1),
  i.e. the one message a device in series with the ADAS ECU can rewrite without a duplicate-ID
  fight. That is what the **ADAS Driving ECU Interceptor** (Kia Carnival Hybrid 2025-27 is
  **Type 2** on the fit list) does — and the sunnypilot maintainer's answer to exactly this
  question: *"Yes, the Interceptor takes care of that warning on your car."*
- Our own `create_ccnc` zeroes the right fields (`ALERTS_2`, `SOUNDS_2`, `DAW_ICON`,
  `FAULT_*`) but cannot win on a car where the ADAS ECU still owns 0x161 — hence the revert.
- The Palisade `ALERTS_364` (0x16C) recipe is a different DBC and does not transfer.

## 6. Open observation — the DAW faulting out

5 of the earlier 20 routes (all one morning trip) show `DAW_SysSta` 15 with `FAULT_DAW = 1`
and `DAW_ICON` orange for long stretches. Not reproduced in the popup capture (all FAULT_*
0). Unresolved; the capture proves the fault state and the alert are separate paths.

## 7. References

- Kia Carnival owner's manual, Driver Attention Warning: break suggestion suppressed for
  the first 10 minutes / 10 minutes after the last suggestion; attention level 1-5.
- sunnypilot forum: `/t/2023-2025-hyundai-palisade-kia-telluride/444` (DAW suppression
  snippet + "level 1 → 6" reverse-engineering), `/t/adas-driving-ecu-interceptor-now-on-sale-formerly-escc-for-can-fd/390`
  (interceptor fit list, Type 2 = Carnival Hybrid 2025-27), `/t/22` post 831 (maintainer:
  interceptor clears this warning).
- Sibling public routes decoded: 2025 Carnival GT-Line diesel HDA2 (AU) walked 5→4→3;
  2027 Carnival Hybrid HDA2 (US) flat 5 — neither popped (short drives).
