# AutoCall — Full Logic, Pipelines and Every Possibility

**Purpose of this file:** one place that explains *how every part of the app thinks*, what can go wrong, and what the app does in each case. It is also the checklist for the next patch.

**Status legend** (describes the `AutoCall.zip` that was delivered — it has **not** been run on a real phone yet):

| Mark | Meaning |
|---|---|
| ✅ | Built in the current zip (logic written + unit-tested on paper; needs device testing) |
| ⚠️ | Partly built — works in the normal case, has a known hole (hole is written next to it) |
| ❌ | **Not built yet** — must be added in the next patch (listed again in section 20) |

---

## 0. Quick answers to your questions

| Question | Short answer |
|---|---|
| **Country code (+91)?** | ❌ **Missing today** (number is dialled as typed). India-only design in §3: fixed **🇮🇳 +91** prefix, user types 10 digits, everything saved as `+91XXXXXXXXXX`, live preview "Will dial: +91 98765 43210", emergency numbers and `*#` codes blocked. No country picker. |
| **How does Weekly work?** | Two different things. **Weekly** = same weekday as the start date, every N weeks. **Regular** = you tick weekdays (Mon–Fri etc.), one time of day, optional *Skip weekend*. Section 5. |
| **Start / end date?** | Start date = first day a call may happen. End date = last day (inclusive, until 23:59:59). After it the schedule becomes *Completed* automatically. Section 5.4. |
| **What if I get a call at the same time?** | ⚠️ Today the app only knows about *its own* call. If another call is active, the scheduled call is still placed (phone puts the first on hold / carrier may reject). Section 9 = the fix: detect any active call → treat as **BUSY** → retry / postpone. |
| **How does Snooze work?** | ⚠️ Snooze exists **only** on the reminder screen / reminder notification (needs *Call reminder* ON). Snoozed call = one standalone call later, never part of a retry chain. Section 10. |
| **SIM — does it switch automatically?** | **Never.** The SIM chosen at the first attempt is used for every retry. If that SIM is missing → failure `NO_SIM` (retryable), it does **not** fall back to the other SIM. Section 7. |
| **Will it ever get stuck?** | Every step has a timeout or a safety net (watchdog, reboot rebuild, duplicate guard). Section 15 lists each "stuck" risk and its guard — and the few holes that remain. |

---

## 1. The big picture (components)

```
 ┌────────────┐  save   ┌──────────────┐  arm   ┌──────────────┐
 │ Editor UI  ├────────►│ ScheduleRepo ├───────►│ AlarmManager │  (exact, Doze-proof)
 └────────────┘         └──────┬───────┘        └──────┬───────┘
                               │ Room DB                │ alarm fires
                   ┌───────────▼───────────┐     ┌──────▼───────┐
                   │ schedule / attempt /  │◄────┤ AlarmReceiver│
                   │ history / quiet_periods│     └──────┬───────┘
                   └───────────▲───────────┘            │
                               │                 ┌──────▼───────┐
                 ┌─────────────┴───┐  decide     │ FireHandler  │  checks, quiet, ask, SIM
                 │   RetryChain    │◄────────────┤              │
                 │ (RetryEngine)   │   result    └──────┬───────┘
                 └─────────────▲───┘                    │ start
                               │ outcome         ┌──────▼────────┐
                               └─────────────────┤ CallWatchService│ places call, watches phone state,
                                                 └───────────────┘ reads call log → answered / not
 Safety nets: Watchdog alarm (slot 15) · ReArm on boot / update / time change / app start
```

**Golden rules** (never broken by any path):
1. Next delay of a retry = **actual fire time + interval** (never planned time + interval).
2. The SIM is captured **once** (attempt 1) and copied to every retry.
3. A duplicate alarm can never create a duplicate call (unique key `scheduleId + occurrenceAt + attemptIndex`).
4. The schedule moves to its next occurrence **before** the call is placed (so a crash mid-call never kills the schedule).
5. Editing / deleting cancels *every* alarm of that schedule.
6. Snooze is manual, retry is automatic — they never fire for the same call.

---

## 2. Data a schedule stores (what each field means)

| Field | Meaning | Default |
|---|---|---|
| `contactName`, `contactPhoneNumber` | Who to call. Number must be stored as **`+91XXXXXXXXXX`** — ❌ see §3 | – |
| `scheduleDate` | Start: first possible occurrence (date **and** time). For Regular the **time of day** comes from here | – |
| `scheduleCallDate` | The **next** planned call (updated after every fire) — what the home card shows | = start |
| `repeatMode` | `ONCE · DAILY · WEEKLY · MONTHLY · REGULAR_WEEKLY` | ONCE |
| `repeatData` | "every N" (N days / weeks / months) | 1 |
| `weekDaysMask`, `skipWeekend` | Regular only. bit0=Mon … bit6=Sun (31 = Mon–Fri). `skipWeekend=true` forcibly removes Sat+Sun | 31 / true |
| `repeatEndAt` | End date = 23:59:59.999 of the chosen end day (local), or null | null |
| `maxRepeatCount`, `occurrencesDone` | Stop after N **occurrences** (0 = no limit). Counted when an occurrence *fires*, even if it is then skipped by Quiet Days | 0 / 0 |
| `retryEnabled`, `retryIntervalMinutes` (5/10/15/30), `retryMaxAttempts` (1–6 **total calls**), `retryStopOnAnswer`, `retryAnswerThresholdSec` (10) | Call Retry | off/10/3/on/10 |
| `askBefore` | "Call reminder": ask first (Call now / Snooze / Skip) | off |
| `ringBeforeCall` | vibrate + short sound 3 s before dialling | off |
| `speakerOn`, `hangUpTime` | best-effort speaker; auto hang-up after N s (0 = off) | off / 0 |
| `snoozeMinutes` | default snooze for the notification button | 10 |
| `simCardChoice` | `AUTO · SIM1 · SIM2` | AUTO |
| `scheduleStatus` | ACTIVE / INACTIVE (completed or stopped by user) | ACTIVE |
| `zoneId` | time zone the wall-clock time belongs to | device |

---

## 3. Phone number — India only (+91) (❌ must be added)

**Scope decision:** the app is for **India only**. There is **no country picker, no country table, no auto-detection of country**. The country code is fixed to **+91** everywhere.

### 3.1 Why it matters
- Today the number is cleaned (`digits + # * , ;`) and dialled as typed. A contact saved as `9876543210` works at home, but can fail while roaming abroad or when the phone adds the wrong prefix. Saving everything as `+91…` makes every call behave the same anywhere.
- Answer detection already compares the **last 9 digits** of the call-log number, so storing `+91…` does not break it. ✅

### 3.2 Editor UI (India only)
- A fixed, non-editable prefix label **🇮🇳 +91** sits in front of the number box (no dropdown).
- The user types only the 10-digit number. Pasting `+91 98765 43210`, `098765 43210` or `919876543210` is accepted and **cleaned down to the 10 digits** automatically.
- A live line under the box: **"Will dial: +91 98765 43210"**. Red text if the number is invalid (with the reason).
- Picking a contact normalises its number at once (contacts often store `+91 98765-43210`).

### 3.3 Normaliser rules (pure Kotlin, unit-tested, no library)
Steps, in order — first match wins:

| # | Input (after removing spaces, `-`, `.`, `(`, `)`) | Action | Stored / dialled |
|---|---|---|---|
| 1 | contains letters, or empty | reject "Enter a valid number" | – |
| 2 | starts with `*` or `#` (USSD such as `*123#`) | reject "USSD codes can't be scheduled" (no normal call → answer can't be detected) | – |
| 3 | is an **emergency number**: `112, 100, 101, 102, 108, 1091, 1098` | reject "Emergency numbers can't be scheduled" (always, no exception) | – |
| 4 | starts with `+91` | keep → must be `+91` + 10 digits | `+91XXXXXXXXXX` |
| 5 | starts with `0091` | replace by `+91` → same check as 4 | `+91XXXXXXXXXX` |
| 6 | 12 digits and starts with `91` | add `+` | `+91XXXXXXXXXX` |
| 7 | 11 digits and starts with `0` (trunk prefix) | drop the `0`, add `+91` | `+91XXXXXXXXXX` |
| 8 | exactly **10 digits** | add `+91` | `+91XXXXXXXXXX` |
| 9 | starts with `1800`, `1860`, `140` (toll-free / service / telemarketing) | **keep as typed** (these are dialled without +91). Note: "service number" | unchanged |
| 10 | starts with `+` or `00` but **another** country code | **allow as typed** with a warning "International number – charges may apply" (if you want India-only blocking, this row becomes "reject") | unchanged |
| 11 | 5–9 digits (landline without STD code, extension) | reject "Add the STD code (e.g. 011 for Delhi)" — cannot be guessed | – |
| 12 | anything else | reject "Enter a valid 10-digit number" | – |

**Mobile check (row 8):** first digit should be **6, 7, 8 or 9**. A 10-digit number starting 2–5 is treated as a **landline with STD code** (e.g. `1123456789` Delhi, `2212345678` Mumbai) and is also accepted as `+91…`. A 10-digit number starting `0` or `1` is rejected.

### 3.4 Examples

| Typed | Result |
|---|---|
| `9876543210` | `+919876543210` |
| `98765 43210` | `+919876543210` |
| `09876543210` | `+919876543210` |
| `919876543210` | `+919876543210` |
| `+91-98765-43210` | `+919876543210` |
| `00919876543210` | `+919876543210` |
| `011 2345 6789` (Delhi landline with STD) | `+911123456789` |
| `23456789` (landline, no STD) | rejected – add STD code |
| `1800 123 4567` | `18001234567` (service number, as typed) |
| `112` | rejected (emergency) |
| `*121#` | rejected (USSD) |
| `+971 50 123 4567` | allowed as typed + international warning |

### 3.5 Where normalisation runs
1. **On Save** – the normalised value is what is stored in the database.
2. **On contact pick** – immediately, so the user sees the result.
3. **At dial time** (`CallPlacer`) – again (idempotent), so rows saved by an older version still work.
4. **History / cards** – show the friendly form `+91 98765 43210` (display only).

### 3.6 Possibilities table

| Situation | Result |
|---|---|
| In India, any format typed | always becomes `+91…` → same behaviour every time |
| Roaming abroad with an Indian SIM | `+91…` reaches India correctly (home-country SIM dials it via the network) |
| Contact saved in 3 different formats | all normalise to the same `+91` string → duplicate warning possible |
| Duplicate number already scheduled at the same time | warning "Another schedule calls this number at that time" (P2) |
| Jio / Airtel / Vi / BSNL | all accept `+91` dialling; no operator-specific handling needed |
| Number is a DND / spam-protected number | call may be blocked by the receiver's carrier → looks like "not answered" |

## 4. Date & time entry rules (editor)

| Case | Behaviour |
|---|---|
| Once, time in the past | ✅ blocked: "The time is in the past" |
| Daily/Weekly/Monthly, start in the past | ✅ allowed; first call = first occurrence after *now* |
| Regular, start date today, time already passed | ✅ first call = next selected weekday |
| 12 h / 24 h | ✅ follows the phone setting |
| End date before start | ✅ blocked |
| No end date | ✅ runs forever (or until `maxRepeatCount`) |
| Regular with zero weekdays (or only Sat/Sun while *Skip weekend* on) | ✅ blocked: "Select at least one weekday" |
| Time falls in a Quiet window | ✅ orange hint "will be skipped" |
| ⚠️ `hangUpTime` shorter than the answer threshold (e.g. 5 s hang-up, 10 s threshold) | hole: a call can never count as "answered" → always retries. **Fix (❌):** editor forces hang-up ≥ threshold + 5 s or shows a warning |
| Editing a schedule | ✅ cancels every old alarm, resets counters (`occurrencesDone = 0`), re-arms |

---

## 5. Weekly, Regular, Daily, Monthly — exact logic

### 5.1 Mode cheat-sheet

| Mode | You choose | Calls happen | Weekend logic |
|---|---|---|---|
| **Once** | date + time | exactly once | – |
| **Daily** | date + time (+ every N days) | every N days | none (Sat/Sun included) |
| **Weekly** | date + time (+ every N weeks) | **same weekday as the start date** | none |
| **Monthly** | date + time (+ every N months) | same date each month, clamped to month end (31 → 28/30) | none |
| **Regular** | start date, **time of day**, weekday chips, *Skip weekend*, optional end date | every ticked weekday | *Skip weekend* ON ⇒ Sat & Sun **never**, even if their bits are set |

### 5.2 Regular algorithm (step by step)
```
effectiveMask = weekDaysMask  AND NOT(Sat|Sun)   if skipWeekend
                weekDaysMask                       otherwise
if effectiveMask == 0            → no occurrence (schedule ends)
day = max(startDate, today-of-"after")
repeat up to 14 days:
    if weekday(day) bit is in effectiveMask:
        candidate = day at time-of-day (in schedule time zone)
        if candidate ≥ start and candidate > after:
            if endAt != null and candidate > endAt → exhausted
            else return candidate
    day += 1
```

### 5.3 Worked examples (dates are real weekdays)

| Setup | Resulting calls |
|---|---|
| Regular Mon–Fri 09:00, Skip weekend ON, start Mon 21 Dec 2026, end Fri 1 Jan 2027 | 21,22,23,24,25 Dec · 28,29,30,31 Dec · 1 Jan → **10 calls**, then status *Completed* |
| Same, but mask = all 7 days, Skip weekend ON (stale mask) | still Mon–Fri only ✅ |
| Same, Skip weekend OFF, mask all days | every day incl. Sat 26 / Sun 27 |
| Regular Mon+Wed+Fri 18:30, start Sat 26 Dec | first call Mon 28 Dec 18:30 |
| Regular, phone says Fri 09:30, schedule 09:00 | next = Mon 09:00 (weekend skipped) |
| Weekly, start Wed 23 Dec 18:00, every 2 weeks | 23 Dec, 6 Jan, 20 Jan … |
| Monthly, start 31 Jan | 28 Feb, 31 Mar, 30 Apr … |
| Daily every 3 days, start 1 Jan, created 21 Dec | next = first 3-day step after now |
| Daily with `maxRepeatCount = 5` | after 5 occurrences fired → Completed |

### 5.4 Start / end date semantics
- **Start date:** the earliest day a call may occur. Before it nothing fires.
- **End date:** stored as **23:59:59.999 of that day** ⇒ a call at 09:00 on the end date **does** happen; the day after nothing does.
- When the next occurrence would be after the end date → `scheduleStatus = INACTIVE` → appears under **Completed**; ▶ restarts it (repeating modes).
- A **retry chain** never goes past the end date: retry planned after end-of-day is dropped (`CANCELLED / END_DATE`).
- `maxRepeatCount` and end date both active → whichever comes first ends it.
- Restart (▶) resets `occurrencesDone = 0`; for a finished **Once** schedule the ▶ opens the editor (needs a new date).

### 5.5 Time zone, DST, manual clock change
*India has **no daylight-saving time** and one zone (IST, UTC+5:30), so DST rows below only matter if the phone is taken abroad. Default logic is kept (wall-clock follows the phone); an optional **"Always IST"** setting is in the patch list.*

| Event | Behaviour ✅ |
|---|---|
| Travel to another zone | wall clock kept (09:00 stays 09:00 **local**): `ZoneShift` rewrites start/end, `ReArm` re-arms |
| DST spring-forward (02:30 doesn't exist) | java.time moves it to 03:30 that day; still one call/day |
| DST fall-back (02:30 twice) | first occurrence used; no double call |
| User changes clock/date manually | `TIME_SET`/`DATE_CHANGED` → full rebuild |
| Possibility (future) | "Fixed time zone" option per schedule (call at 09:00 India time even abroad) |
| Indian work patterns | ⚠️ many offices work **Mon–Sat**. Today the user must turn *Skip weekend* OFF and untick Sunday by hand. **Add quick presets (❌ P1):** `Mon–Fri` · `Mon–Sat` · `Every day` · `Custom` |
| Public holidays (Diwali, Republic Day…) | not handled (possible future: optional "Skip Indian public holidays" list) |

---

## 6. Pipeline A — creating / saving a schedule

```
Tap Save
 ├─ validate (phone, past time, weekdays, end date)         ── fail → Snackbar, stay
 ├─ ❌ normalise number → +91XXXXXXXXXX ; reject emergency / USSD / invalid (§3)
 ├─ build Schedule (zoneId = device zone, occurrencesDone = 0)
 ├─ new?  insert → alarmCode = id*16
 │  edit? cancelAll(id) + cancelPending(EDITED) + update
 ├─ armNext():   next = Recurrence.next(core, now)
 │     skip any occurrence that already has an attempt row (already fired)
 │     next == null → status INACTIVE (completed)
 │     else scheduleCallDate = next ; arm slot 1 at max(next, now+1.5 s)
 └─ finish()  →  home list updates (Flow)
```

### Alarm slots (request code = scheduleId × 16 + slot)
| Slot | Use |
|---|---|
| 1 | scheduled occurrence = attempt 1 |
| 2–6 | retry attempts 2–6 |
| 8 | snooze |
| 10 | "Call now" (direct, no alarm) |
| 15 | watchdog (evaluates a call whose monitor died) |
`cancelAll` = loop 0..15 → **no orphan alarms**.

---

## 7. SIM logic (dual SIM, auto, switching)

### 7.1 Selection model
| Editor state | Stored | Meaning |
|---|---|---|
| nothing ticked | `AUTO` | use the phone's default voice SIM |
| SIM 1 ticked | `SIM1` | slot 0 |
| SIM 2 ticked | `SIM2` | slot 1 |
Tapping a ticked SIM again clears it → AUTO. The picker is hidden when fewer than 2 SIMs are active (and choice is AUTO).

### 7.2 Resolution table (`SimResolver`)
| Choice | Phone state | Result |
|---|---|---|
| AUTO | 0 or 1 active SIM | system default ✅ |
| AUTO | 2 SIMs, default-voice SIM set | that SIM ✅ |
| AUTO | 2 SIMs, phone set to **"Ask every time"** | ⚠️ `NO_SIM` (ambiguous) → every call fails → **stuck-looking**. **Fix (❌):** editor warns "Your phone asks which SIM to use – choose SIM 1 or SIM 2 for this schedule" and blocks saving AUTO in that state |
| SIM1 / SIM2 | that slot has a SIM | that SIM ✅ |
| SIM1 / SIM2 | slot empty / SIM removed | `NO_SIM` (retryable) ✅ — **no fallback to the other SIM** |
| any | READ_PHONE_STATE denied | AUTO → default; SIM1/2 → `NO_SIM` ⚠️ (permission screen warns) |
| any | airplane mode | `NO_NETWORK` ✅ |

### 7.2b India dual-SIM notes
- Most Indian phones are dual-SIM (Jio + Airtel / Vi / BSNL). Many users set the phone to **"Ask every time"** for calls — the single most likely cause of `NO_SIM` loops. The editor must force an explicit **SIM 1 / SIM 2** choice in that case (P1).
- A data-only SIM (e.g. Jio data + Airtel calls) is common: always let the user pick the **calling** SIM; AUTO uses the default *voice* SIM, not the data SIM.
- Jio is VoLTE-only: with no 4G/VoLTE coverage the call fails quickly → `PLACE_FAILED` → retried (useful in patchy areas).

### 7.3 Retry + SIM
- SIM choice is copied into attempt 1's row and **re-used by attempts 2…6** even if the user edits the schedule's SIM later (editing cancels the chain anyway).
- "Switch SIM automatically when the first fails" is **deliberately not built** (spec: a retry must never switch SIM). Possible future toggle "Fallback SIM" default OFF.
- SIM 1/2 means **slot**, not a phone number. If the user swaps the two SIM cards, "SIM 1" now means the other number.
- eSIM / dual-standby phones: mapped through subscription id → phone account; if the phone maker doesn't expose accounts → `NO_SIM` with a clear reason in history.

---

## 8. Pipeline B — a scheduled call fires (primary path)

```
Alarm (slot 1) → AlarmReceiver (goAsync) → FireHandler.handle
 1 load schedule ─ missing/deleted?            → cancelAll, stop
 2 slot 1 but schedule INACTIVE?               → ignore
 3 find attempt row (id, occurrenceAt, idx)
      already done / already fired?            → (slot 1: re-arm next) STOP   ← duplicate guard
 4 create attempt row #1 (PENDING, simChoice copied, chainEnabled = retryEnabled)
 5 afterFire(): occurrencesDone+1, arm NEXT occurrence          ← schedule survives a crash
 6 askBefore?  → mark row SKIPPED(ASKED), history "Reminder shown",
                 show full-screen notification / ask screen → STOP (see §10)
 7 Quiet Days? → SKIPPED(QUIET_DAYS), history, STOP (chain ends)
 8 pre-checks:  no telephony · CALL_PHONE missing · airplane · own call active · SIM unavailable
                 any failure → RetryChain.onAttemptFinished(failure)  → retry logic (§11)
 9 row.firedAt = now ; arm watchdog (slot 15) at now + max(hangUp,60)s + 180 s
10 start CallWatchService (foreground)
```

### CallWatchService (one attempt)
```
show "Calling – attempt n" notification · partial wake lock (≤15 min)
ringBeforeCall? vibrate + tone ~3 s
place call:  TelecomManager.placeCall(tel:+…, SIM account)      ← primary
             fallback: ACTION_CALL intent (needs overlay permission on some ROMs)
register phone-state callback
wait up to 45 s for OFFHOOK   → never → PLACE_FAILED
hangUpTime>0 → endCall() after N s (needs ANSWER_PHONE_CALLS)   speakerOn → try speaker after 2 s
wait for IDLE (call ended)  → wait 1.5 s → read call log (outgoing, same number, ≥ firedAt-5 s)
      DURATION ≥ 10 s  → answered       DURATION < 10 s → not answered
      call log unreadable → guess from time off-hook (≥ threshold+8 s)
→ RetryChain.onAttemptFinished → stop service
```

---

## 9. Phone already busy / incoming call at the same moment

| Situation | Today | Target behaviour |
|---|---|---|
| Our own call still running when another schedule fires | ✅ detected → `BUSY` (attempt FAILED, history shows reason) | same |
| **User is in a normal call** (phone/WhatsApp/carrier) when the alarm fires | ❌ not detected — `placeCall` is still issued; phone may put the first call on hold or carrier rejects → unpredictable | check `TelephonyManager.callState != IDLE` in pre-checks → reason `BUSY` |
| **Incoming call is ringing** at the scheduled second | ❌ same hole | `BUSY` |
| User answers an incoming call *while* our call is dialling | our call ends/holds; call log says not answered → treated as **not answered** → retry | fine; optionally reason "interrupted" |

### What `BUSY` should do (design to implement)
1. **Retry enabled:** `BUSY` counts as a failed attempt → next attempt after the interval (same rules: quiet, conflict, end date, next occurrence).
2. **Retry disabled:** do **not** lose the call silently → postpone **once** by 2 minutes (max 3 postponements = 6 min), then record `FAILED / BUSY` + notification "Couldn't call X – you were on another call". (❌ not built)
3. Two schedules due in the same minute: the second gets `BUSY` while the first is active ⚠️ → target: **queue** — start the second 60–90 s after the first ends (or after 2 min).
4. Never hang up or interrupt the user's own call.

---

## 10. Snooze, Skip, Call now — exact behaviour

### 10.1 Where they exist
| Control | Where | Requires |
|---|---|---|
| Snooze 5/15/30/45/60/90 min | Reminder screen (`AskCallActivity`) | *Call reminder* ON ⚠️ |
| Snooze (default minutes) | Reminder notification button | *Call reminder* ON |
| Skip | Reminder screen / notification | *Call reminder* ON |
| Call now | Reminder screen, notification, long-press menu on a card | any schedule |
| ⚠️ Snooze for a schedule **without** reminder | **does not exist** | possible add: notification action "Snooze" on the "Calling…" notification (❌) |

### 10.2 Reminder flow (askBefore = ON)
```
scheduled time → FireHandler step 6
   • occurrence row marked SKIPPED(ASKED) (so it can't fire twice)
   • next occurrence already armed
   • full-screen notification + screen (90 s countdown, shows over lock screen)
 user taps:
   CALL (green)  → callNow(): new occurrence = now, attempt 1, retry chain ACTIVE if retry is on
   SNOOZE N min  → snooze(): cancel retry slots, cancel pending rows (SNOOZED), arm slot 8 at now+N
   SKIP (red)    → history SKIPPED, chain cancelled
   nothing (90 s)→ skip with reason ASK_TIMEOUT
```
- **Snoozed call** when it fires (slot 8): *one* standalone call, `chainEnabled = false` ⇒ **no retry**, no quiet check, does **not** change the schedule's normal next occurrence.
- Snooze twice: each snooze cancels the previous snooze alarm (same slot 8 request code) ✅.
- Snooze pushes past the next normal occurrence (e.g. daily call, snooze 90 min × many)? Both exist independently; the normal one fires on time, the snoozed call fires too (two calls) — acceptable, visible in history.
- ⚠️ **Hole:** if notifications are denied **and** overlay permission is missing, the reminder can't be shown → the occurrence is lost silently. **Fix (❌):** detect before arming; show permission banner; record history "Reminder could not be shown"; optional setting "If reminder can't be shown: Call / Skip" (default Skip).

### 10.3 Call now
- Cancels retry slots + snooze, marks pending rows `CANCELLED(CALL_NOW)`, **resets the chain to attempt 1**, ignores Quiet Days (manual action), does **not** move the schedule's next occurrence.
- Works for Active and Completed schedules.

### 10.4 "I got a call at the same time — can I snooze?"
- Not during a normal schedule (no reminder). With reminder ON, the reminder screen appears on top; the user can Snooze.
- If the user is in a call and reminder is ON: reminder screen still appears (full-screen intent is shown as a heads-up during calls). ⚠️ Tapping CALL there would start a second call → target: the CALL button checks the busy state and shows "You're on a call – snooze instead?".

---

## 11. Pipeline C — Call Retry (outcome → decision)

### 11.1 Decision table (`RetryEngine.decide`, pure & unit-tested)
Order matters — first match wins:

| # | Condition | Result |
|---|---|---|
| 1 | retry off for this attempt (disabled, snoozed call) | end chain; record attempt outcome |
| 2 | connected ≥ threshold **and** *Stop when answered* | `ANSWERED`, end |
| 3 | attempt index ≥ max calls (1–6) | end: `MISSED` (or `ANSWERED` if answered & stop-off) |
| 4 | `next = firedAt + interval` is after the **end date** | end: `CANCELLED / END_DATE` |
| 5 | `next` ≥ next occurrence of the same schedule | end: `MISSED / OVERLAP` |
| 6 | `next` inside a **Quiet** window | end: `SKIPPED / QUIET_DAYS` (dropped, not deferred) |
| 7 | another schedule is due within ±60 s of `next` | end: `SKIPPED / CONFLICT` (yield) |
| 8 | else | place attempt n+1 at `next` (exact alarm, slot n+1) |

### 11.2 What counts as "answered"
| Outcome | Call log `DURATION` | Result |
|---|---|---|
| Rings, nobody picks up | 0 | not answered |
| Declined / busy tone / switched off (network says "not reachable", duration 0) | 0 | not answered |
| Person picks up, talks | ≥ 10 s | answered ✅ |
| Person picks up and hangs up in 4 s | 4 | not answered (threshold) → retry |
| ⚠️ **Voicemail / auto-attendant answers** | often ≥ 10 s | **counted as answered** — cannot be detected by any normal app. Mitigation: threshold setting (future 5–30 s), note in the editor |
| ⚠️ Carrier plays a long "phone is switched off" announcement *after connecting* | > 0 | may count as answered. Same mitigation |
| Caller tune / ringback tune (very common on Indian networks) | plays **before** the person answers; call-log `DURATION` starts only at answer → **not** counted ✅ |
| Indian operator announcements ("the number you have dialled is switched off / not reachable / busy") | normally played without a connected call → duration 0 → not answered ✅. If an operator connects first, a long message may reach ≥ 10 s and count as answered ⚠️ (threshold setting P2) |
| Call log permission denied | unknown | heuristic: off-hook time ≥ threshold + 8 s ⇒ answered (less accurate; warning on permissions screen) |

### 11.3 Timeline examples
**B1** interval 10, calls 3, nobody answers: `14:30 → 14:40 → 14:50 → stop` (attempt 3 ends chain: MISSED).
**Doze:** attempt 1 planned 14:30 but fired 14:37 → attempt 2 at **14:47**, attempt 3 at ≥ **14:57** (each from its *actual* fire time; never back-to-back).
**Quiet:** Quiet 22:00–07:00, daily call 21:55, interval 10 → attempt 2 would be 22:05 → dropped, chain ends (`SKIPPED`).
**Overlap:** hourly-style schedule is not possible; but daily 23:50 with interval 30 × 6 → attempts stop before next day's 23:50 (fine); a Regular call Fri 23:50, retries run into Sat 00:xx ⇒ allowed (only the *next occurrence* is the boundary, and Skip weekend only affects **primary** calls — a Friday-night chain may continue after midnight).
**Conflict:** A's retry 10:10:00, B's scheduled call 10:10:30 → A's retry dropped, B calls.
**End date:** last day 1 Jan, call 23:55, retry 10 min → next 00:05 on 2 Jan > end → dropped.

### 11.4 Failures are retryable (unless retry is off)
`NO_SIM`, `NO_NETWORK` (airplane), `PLACE_FAILED`, `BUSY`, `DEVICE_OFF` (phone was off) → same decision table.

### 11.5 History row per attempt
`Attempt 2 of 3` + pill (Answered / Not answered / Failed / Skipped / Cancelled) + reason text (e.g. "SIM not available").
Notification after the **final** failed chain: "Call not answered – X did not answer (3 attempts)". ⚠️ For schedules **without** retry a failure only appears in History/Error tab — **add a failure notification for every failed call (❌)**.

---

## 12. Quiet Days & Conflict protection

| Rule | Detail |
|---|---|
| Quiet window | name, start time, end time (may cross midnight), days mask, enabled switch; optional date range (DB ready, UI later) |
| Applies to | scheduled (primary) calls **and** retries. **Not** to Call now / Snooze (manual) |
| Primary inside quiet | skipped, history `SKIPPED / Quiet Days`, schedule continues to next occurrence |
| Retry inside quiet | dropped, chain ends |
| Home screen | orange moon icon on affected cards + banner "Quiet Days active" |
| Conflict | ±60 s around another **active** schedule's next call or another **pending retry**. A *primary* call always wins; only retries yield |
| Two primaries same minute | ⚠️ both fire; second sees `BUSY` — fix = queue (§9) |

---

## 13. Pipeline D — after reboot, update, time change, app start (`ReArm`)

```
trigger: BOOT_COMPLETED · MY_PACKAGE_REPLACED · TIMEZONE_CHANGED · TIME_SET · DATE_CHANGED · app process start
for every ACTIVE schedule:
   zone changed?  shift start/end keeping wall-clock
   cancel slots 1–6 and 8   (watchdog 15 kept)
   pending retries NOT yet fired:
        planned in the future            → re-arm at planned time
        overdue ≤ interval               → fire in 2 s
        overdue > interval (phone was off)→ record FAILED(DEVICE_OFF) and let the chain continue from now
   calls in flight (fired, no result)   → (re)arm watchdog
   main occurrence missed while off by > 5 min → history "MISSED – phone was off"
   armNext with 5-minute grace (missed ≤ 5 min still fires) ; skips occurrences that already have a row
```
| Possibility | Result |
|---|---|
| Phone off at call time, back within 5 min | call fires late ✅ |
| Back after > 5 min | occurrence skipped, logged, next one armed ✅ |
| Reboot during a retry chain | retry re-armed ✅ (B3) |
| User **force-stops** the app in Settings | Android deletes **all** alarms. Nothing runs until the app is opened again (then `ReArm`). Unavoidable → tell users; banner idea (❌) "Open AutoCall once after force-stop" |
| App data cleared / uninstall | everything gone |
| Exact-alarm permission revoked then re-granted | ⚠️ alarms are fallback-inexact until next rebuild. **Add receiver** for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` (❌) |
| Battery optimisation / OEM auto-start off (Xiaomi, Oppo, Vivo, Huawei…) | alarms may be delayed or killed → Permissions screen asks for battery exemption; user may also need the OEM "Autostart" switch |
| Direct-boot (locked phone right after boot) | only `BOOT_COMPLETED` is used (DB is unreadable before first unlock) ✅ |

---

## 14. Editing, deleting, stopping while things are running

| Action | Effect |
|---|---|
| **Edit** (idle) | cancel all alarms, pending rows → `CANCELLED(EDITED)`, re-arm from new settings |
| **Edit during a running call** | call continues; its result is ignored (row already cancelled); new settings apply to future calls. No crash, no duplicate |
| **Delete** (swipe / menu) | soft-delete + cancel all alarms + cancel pending; Snackbar **UNDO** re-arms |
| **Stop (■)** | cancel all, status INACTIVE (shows in Completed), can ▶ restart |
| **Retry chain in progress + Stop/Delete** | remaining retries cancelled immediately (B4) |
| **Clear history** | only history rows; schedules untouched |

---

## 15. "Will it get stuck?" — guards and remaining holes

| Risk | Guard | Remaining hole |
|---|---|---|
| Alarm never fires (Doze) | `setExactAndAllowWhileIdle` | OEM kills / force-stop (§13) |
| Service dies mid-call | Watchdog alarm → reads call log, continues chain | watchdog waits ≥ 4 min |
| Call never connects | 45 s dial timeout → `PLACE_FAILED` → retry | – |
| Call never ends | service waits for IDLE; wake-lock expires after 15 min (service keeps running) | none |
| Watchdog fires while a long call is still running | re-arms itself +60 s while phone is busy ✅ | – |
| Same alarm delivered twice | unique attempt key → second ignored ✅ | – |
| Process death between "arm next" and "call" | next occurrence already armed (step 5) ✅ | – |
| `CallWatchService.active` flag stuck | static flag resets with the process; `finally` always clears it ✅ | – |
| Notification permission off | calls still work; reminder/notifications won't show | ⚠️ reminder case (§10.2) |
| Telephony missing (tablet) | `PLACE_FAILED` with history entry | – |
| Exact alarms denied | falls back to inexact (call may be minutes late) + banner on Permissions screen | re-arm on permission change ❌ |
| Database migration | fresh DB `autocall_app.db` v1; **no destructive fallback**; future versions need explicit migrations | old 1.0.1 data not imported |

---

## 16. Permission matrix (what breaks without what)

| Permission | Needed for | If missing |
|---|---|---|
| CALL_PHONE | placing calls | every call `PLACE_FAILED` |
| READ_PHONE_STATE / READ_PHONE_NUMBERS | SIM list, call-state callback | SIM1/SIM2 → `NO_SIM`; watching impossible → `PLACE_FAILED` |
| ANSWER_PHONE_CALLS | auto hang-up | hang-up setting ignored |
| READ_CALL_LOG | **answered vs not** | guess by hook time (inaccurate) |
| POST_NOTIFICATIONS | monitor, reminders, result notices | silent app; reminder lost ⚠️ |
| SCHEDULE/USE_EXACT_ALARM | exact minute | late calls |
| SYSTEM_ALERT_WINDOW, USE_FULL_SCREEN_INTENT | reminder on lock screen / from background | reminder only as heads-up |
| REQUEST_IGNORE_BATTERY_OPTIMIZATIONS | reliability on aggressive ROMs | delays |
| READ_CONTACTS | not required (picker returns a one-time grant) | – |

---

## 17. Every failure reason → meaning → what happens

| Reason code | Shown as | Cause | Retried? | User fix |
|---|---|---|---|---|
| NOT_ANSWERED | Nobody answered | rang out / declined | yes | – |
| NO_SIM | SIM not available | chosen SIM missing, ambiguous default, phone-state permission off | yes | choose SIM, grant permission |
| NO_NETWORK | No network or airplane mode | airplane mode on | yes | turn off |
| PLACE_FAILED | Could not place the call | permission, telephony missing, Telecom refused, 45 s no dial | yes | grant Phone permission |
| BUSY | Another call was in progress | own or (❌ target) any other call | yes / postpone | – |
| DEVICE_OFF | Phone was off | overdue after reboot | yes (chain continues) | – |
| QUIET_DAYS | Quiet Days | window | no (ends) | edit quiet window |
| CONFLICT | Yielded to another schedule | ±60 s clash | no | – |
| OVERLAP | Next occurrence reached | chain reached next call | no | use shorter interval/fewer calls |
| END_DATE | End date reached | chain beyond last day | no | – |
| ASKED / ASK_TIMEOUT | Reminder / no answer to reminder | reminder flow | no | – |
| USER_SKIP / USER_CANCEL / SNOOZED / CALL_NOW / EDITED / DELETED | manual actions | user | no | – |
| DOZE_DELAY | Delayed by battery saver | fired > 2 min after plan | info only | battery exemption |

---

## 18. Home screen logic

| Element | Rule |
|---|---|
| Tabs | **All** (not deleted) · **Upcoming** (active & next call in future) · **Completed** (INACTIVE) · **Error** (latest history row is FAILED or MISSED) |
| Card dot | green active · red inactive · orange-red error |
| Card time | next call (`scheduleCallDate`) for repeating, start date for Once |
| Repeat row | icon + "Every day / Every 2 weeks / Regular", Mo–Su letters (bold = active day), **retry badge `x3 / 10 min`**, end date line |
| Card icons | quiet-moon, speaker, auto-hang-up, bell (reminder) |
| Overlap banner | two active schedules within 60 s |
| Search | name, title, number |
| Swipe either way | delete with UNDO |
| Long-press | Edit · Call now (confirm) · History (filtered) · Delete |

---

## 19. Test matrix — what to try on the phone (tick each)

**Regular / dates**
- [ ] Regular Mon–Fri 09:00, Skip weekend ON, set 2 minutes ahead on a weekday → fires; next shows next weekday
- [ ] Toggle Skip weekend ON → Sat/Sun chips uncheck and grey out
- [ ] End date = today → after today's call status becomes Completed
- [ ] Change phone date to Saturday → no call; Monday → call
- [ ] Change time zone → call time follows local wall clock

**Retry**
- [ ] Retry 5 min × 3, don't answer → calls at T, T+5, T+10, History shows "Attempt 1/2/3 of 3"
- [ ] Answer attempt 1 (talk > 10 s) → chain stops
- [ ] Answer attempt 2 → chain stops after it
- [ ] Reject instantly → counts as not answered
- [ ] Reboot between attempts → attempt still happens
- [ ] Delete schedule between attempts → no more calls
- [ ] Airplane mode on → `NO_NETWORK` rows, retry after interval
- [ ] Dual SIM: SIM 2 chosen, remove SIM 2 → `NO_SIM`, never uses SIM 1

**Interruptions**
- [ ] Be on a call when the schedule fires (❌ until busy-detect patch)
- [ ] Reminder ON: Snooze 5 min → one call after 5 min, no retries
- [ ] Reminder ON: do nothing 90 s → skipped (History: no answer to reminder)
- [ ] Quiet Days covering the time → skipped
- [ ] Two schedules same minute → second shows BUSY (❌ queue patch)

**Robustness**
- [ ] Force-stop app → open app → alarms rebuilt
- [ ] Battery saver ON + screen off 1 h → call still on time
- [ ] Type `9876543210`, `09876543210`, `+91 98765 43210`, `919876543210` → all show "Will dial: +91 98765 43210" (❌ until §3)
- [ ] Type `112`, `*121#`, `23456789` → rejected with a clear message (❌ until §3)

---

## 20. Patch list (what to build next, in priority order)

| Pri | Item | Why |
|---|---|---|
| **P0** | India-only number handling: fixed `+91` prefix, 10-digit input, normaliser + preview, emergency/USSD/invalid rejection (§3) | wrong number / roaming failure |
| **P0** | Detect *any* active/ringing call → `BUSY`, postpone-or-retry, queue simultaneous schedules (§9) | second call on top of user's call |
| **P0** | Reminder can't be shown (no notification/overlay permission) → don't lose silently (§10.2) | silent lost call |
| **P1** | SIM "Ask every time" detection → force explicit SIM in editor (§7.2) | calls failing forever |
| **P1** | Failure notification for every failed call, not only retry chains (§11.5) | user unaware |
| **P1** | Hang-up time vs answer threshold validation (§4) | retry loop |
| **P1** | Re-arm on exact-alarm permission change; "open app after force-stop" hint (§13) | dead alarms |
| **P2** | Snooze action on the "Calling…" notification for non-reminder schedules (§10.1) | convenience |
| **P2** | Answer-threshold setting (5–30 s) + voicemail warning (§11.2) | false "answered" |
| **P1** | Weekday presets `Mon–Fri · Mon–Sat · Every day` (§5.5) | Indian work patterns |
| **P2** | "Always IST" option (§5.5) | phone taken abroad |
| **P2** | Import old 1.0.1 database | data continuity |

---

## 21. One-screen summary of the promise

> *At the chosen minute (exact alarm) AutoCall normalises the number to **+91XXXXXXXXXX** (India only), picks the chosen SIM, places the call from a foreground service, decides **answered / not answered** from the call log, and — if Retry is on — schedules the next try **interval minutes after the real fire time**, using the same SIM, stopping at the end date, next occurrence, Quiet Days, or any conflict. Everything is rebuilt from the database after reboot, update or time change; a watchdog rescues any call whose monitor died. Reminder, Snooze, Skip and Call now are always manual and never mix with automatic retries.*
