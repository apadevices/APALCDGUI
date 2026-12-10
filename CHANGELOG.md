# Changelog

## [1.7.1] — 2026-12-10

### Fixed

- **ESP32 / ESP8266: saved data could be lost.** The library opened the EEPROM with 502 bytes for the brightness and 510 for the timers. On ESP32 a smaller `EEPROM.begin()` cuts off the data behind it, so loading or saving the brightness dropped the saved timer slots, and settings of other APA libraries at higher addresses (APAPUMP, APASENSE) too. It now opens 600 bytes once (the whole APA address map) and leaves an EEPROM that is already open large enough alone. AVR and STM32 are not affected. Build-tested only.
- **Wrong Arduino IDE instructions.** The header, README, API reference and examples 02, 04, 05 and 06 said to `#define` `APA_LCD_USE_DS3231`, `APA_LCD_MAX_SCREENS` etc. in the sketch. That never reaches the library's own `.cpp`: `setRTC()` then fails to link, and different array sizes corrupt memory. They now say to use `build_flags` (PlatformIO) or to change `src/APALCDGUI.h` (Arduino IDE).

No API, RAM or AVR code change.

## [1.7.0] — 2026-09-29

### Added

- **`addTimerModal(onSave)` and `openTimerScreen()` — open the timer schedule from another screen, without spending a menu slot.** `addTimerModal()` registers the same timer screen as `addTimerScreen()` (same slots, EEPROM and getters) but keeps it out of the KB1 rotation; `openTimerScreen()` opens it, typically from a screen's `onSave` (e.g. a "Schedule: EDIT" choice next to the pump mode — the same pattern as `startCalibration()`). SAVE and KB1 then return to the screen that opened it instead of HOME. Zero extra RAM (uses the last free bit of the timer's packed state byte). Driven by APA-CONTROLLER, where the filtration schedule belongs on the pump screen.

### Fixed

- **Leaving the timer screen without saving kept the unsaved schedule active.** Slot edits were written straight into the live slots, and KB1 ("discard") or a menu timeout only left the screen — so `isTimerActive()` / `getTimerTotalMinutes()` followed the unsaved schedule until the next reboot reloaded EEPROM. Now KB1 and the menu timeout reload the saved slots, as the original design intended.

## [1.6.2] — 2026-09-28

### Fixed

- **"Confirm action?" prompt had a cursor that never moved, and a double press could fire the action.** The prompt drew a static `>*NO ... *YES` but was really two buttons (KB1 = NO, KB2 = YES): turning a knob did nothing, and a second KB2 press right after opening a `confirm=true` action fired it immediately — for an action like dosing-pump priming (which bypasses dosing safety checks) that is a real risk. Now the `>` starts on **NO**, turning KB2 right/left selects YES/NO, pressing KB2 carries out the selection (YES fires the action and moves the cursor to SAVE, as a plain action does), and pressing KB1 always cancels. Zero extra RAM. Found on real hardware by APA-CONTROLLER's Priming screen.
- **ESP8266 build warnings.** The RTC modal's `snprintf` buffers were 5 bytes for `int16_t` values, which GCC flags as possible truncation (`-Wformat-truncation`); now sized for the full `int16_t` range. Examples `04_rtc`, `05_multi_home` and `07_calibration` also warned; their values are now range-bounded. The library and all examples build without warnings on all five platforms.

### Changed

- **Knob wording is function-only everywhere.** Examples described KB1/KB2 as "right knob"/"left knob", which is only true for one board's wiring — on other boards (including APA Devices' own) KB1 sits on the left. Every example, the `APALCDGUI.h` notes and the design spec now name the knobs by what they do: KB1 navigates screens, KB2 moves the cursor and edits.
- README and `docs/API.md` describe the new confirm-prompt behaviour.

## [1.6.1] — 2026-09-28

### Fixed

- **`APALCDGUI_VERSION` reported `"1.4.0"`** — the macro in `APALCDGUI.h` had not been updated since 1.4.0, so 1.4.x–1.6.0 all reported the wrong version to code that reads it (e.g. example 05's status page). Now `"1.6.1"`.
- **Example home screens wrote into columns the library owns, or past column 20.** Row 2 cols 17-19 are the passive-alert indicator and row 3 cols 17-19 the page indicator (multi-page home); both are drawn after the home callback, so anything written there was erased:
  - `01_minimal`: row 2 showed `12:3` instead of `12:34`.
  - `02_8screens`, `05_multi_home`: the uptime row lost its `h` unit.
  - `03_alerts`: row 1 was 21 chars; row 2 ran into the alert indicator. The labels were also wrong (R+2 is the critical passive alert, the active alerts are R+3/R+4) — now `Passive: R+1 R+2` / `Active:  R+3 R+4`.
  - `05_multi_home`: page 2's `Total acid` row lost its `ml` unit under the page indicator; page 3 rows were 21-22 chars; `doseStr`/`fwStr` buffers were one byte short for larger values (now 8).
  - `04_rtc`: the time row was 21 chars (harmless truncation, now exactly 20).
- Examples `02_8screens` and `05_multi_home`: home-screen `buf` enlarged 21 → 22 (worst-case `int16_t` ORP value); `01_minimal` now uses realistic pH/ORP setpoint fields.

## [1.6.0] — 2026-09-28

### Added

- **`isTimerActive(nowMin)`** — returns `true` when any timer slot covers the given minute of the day (0–1439). Handles slots that run across midnight. Use it as the schedule bridge instead of comparing `getTimerStart()`/`getTimerEnd()` yourself: `pump.begin([]() { return gui.isTimerActive(nowMin); })`.

### Fixed

- **Timer slots across midnight were not handled.** The timer screen lets the operator set an end time before the start time (e.g. `22:00-02:00`, or `22:00-00:00` for "until midnight"), but nothing read such a slot correctly: `getTimerTotalMinutes()` wrapped around and returned ~64000 minutes, the screen's own `Total:` row silently skipped the slot, and the documented control-loop pattern (`start <= now < end`, used in README, API.md and example 06) never switched it on. Such a slot now runs across midnight everywhere. A slot whose start equals its end is off (`00:00-00:00` stays "disabled", as before). Found while wiring the APA-CONTROLLER filtration pump schedule.
- **`getTimerTotalMinutes()` counted overlapping slots twice** (`08:00-12:00` + `10:00-14:00` gave 8 h instead of 6 h). It now counts every half-hour covered by any slot once, so the value is the real daily run time (max 1440) — correct as an APAPUMP daily target. The screen's `Total:` row uses the same function, so the two can no longer disagree.

### Changed

- README, `docs/API.md` and `examples/06_timers` use `isTimerActive()` in place of the manual start/end loop. `keywords.txt` gains `isTimerActive` and the previously missing `getTimerTotalMinutes`.

## [1.5.0] — 2026-09-21

### Added

- **Generic two-point guided calibration screen**: `addCalibrationScreen()`, `startCalibration()`, `setCalMessage()`, and a new `ST_CAL_PROMPT` state (12 → 13 states). APALCDGUI has no concept of what is being calibrated — the two known-value parameters and two callbacks fully describe the process, so one registration serves any two-point sensor (pH, ORP, or otherwise). Launched as a modal from a `FIELD_CHOICE`-toggle-plus-`onSave()` pattern (recommended, matches every other settings screen's select-toggle-then-SAVE convention), not KB1-navigable. New capacity constant `APA_LCD_MAX_CAL_SCREENS` (default 2), new timing constants `APALCDGUI_CAL_CAPTURED_MS` (1500ms) and `APALCDGUI_CAL_RESULT_MS` (3000ms). Developed and real-hardware-verified (both a pH-shaped and an ORP-shaped calibration) against `apadevices/APAPHX2_ADS1115` as the reference sensor library. See `docs/API.md`'s new "Calibration screen" section and `examples/07_calibration/` for a complete working example.

### Fixed

- **`_checkMenuTimeout()` never exempted the new calibration-prompt state**, so the ~200-560s blocking capture inside a real sensor's `calibratePoint1()`/`calibratePoint2()` left the idle timer stale, forcing an immediate return to HOME the instant the first calibration point finished — before the second point's prompt was ever reachable. Fixed by adding `ST_CAL_PROMPT` to the same exemption already given to the RTC modal — this is also the operationally correct behavior, since a real operator rinsing a probe and preparing the next buffer solution genuinely needs more than the default 60s idle window.
- **`_stateFlashSave()` silently discarded a state change made by the screen's own `onSave()` callback.** It called `onSave()` first, then unconditionally forced `ST_NAV` right after — so an `onSave()` that itself calls `startCalibration()` (which transitions to `ST_CAL_PROMPT`) had that transition immediately overwritten, indistinguishable from `onSave()` having done nothing. Fixed generally (not calibration-specific): the function now snapshots `_state` before calling `onSave()` and only forces the normal `ST_NAV`/"Settings saved!" behavior if `onSave()` didn't already redirect elsewhere — any future feature that wants its own `onSave()` to launch another screen or modal now works safely.
- **`_blUpdate()` (backlight dim/off) shares the same `_inputMs`-staleness hazard as the menu-timeout bug above, and was missed the first time.** `_inputMs` "feeds both timeouts" but only the menu-timeout one was exempted initially. Without a fix, the first `_blUpdate()` call after a multi-minute blocking calibration capture could snap the backlight straight to dim or fully off right when the operator needs to read the result. Fixed by refreshing `_inputMs` (via `_touchInput()`) immediately after each blocking capture call returns.
- Calibration prompt's row-3 button hint listed KB1/KB2 in the wrong order (`"KB2=Go...KB1=Back"`) relative to the RTC modal's own established convention (KB1's action left, KB2's right — `">*NO...*YES"`). Fixed to `"KB1=Back     KB2=Go"`. Buttons themselves always worked correctly — purely a mislabeled hint.
- `addCalibrationScreen()`'s own doc comment in `APALCDGUI.h` showed a stale `FIELD_ACTION`-based usage example, superseded by the `FIELD_CHOICE`+`onSave()` redesign above. Corrected to the real, hardware-confirmed pattern.

## [1.4.3] — 2026-09-20

### Fixed

- **Both-buttons RTC modal gesture (`setRTC()`) only worked reliably on a genuinely simultaneous double-press, confirmed by real-hardware testing and traced to the source.** `_checkBothPress()`'s "both held together" timer (`_bothMs`) can never start earlier than whichever button was pressed second, but `_checkLongPress()` independently raced each button's *own* individual press time against the same 800ms threshold — so whichever knob physically went down first (essentially always, since a human can't press two separate knobs at the exact same millisecond) crossed its own long-press threshold first and fired its single-button action (opening brightness) before the both-press gesture ever got a chance, permanently cancelling that attempt at the RTC modal. `_checkLongPress()` now skips individual per-button long-press detection entirely whenever both buttons are currently held, deferring fully to `_checkBothPress()` — the RTC modal (and any user `setBothPressedCallback()`) now opens reliably regardless of the natural timing offset between two physical button presses.

## [1.4.2] — 2026-09-20

### Fixed

- `addHomeScreen()`/`setHomeCallback()`'s own doc comment (in `APALCDGUI.h`, `README.md`, and `docs/API.md`) claimed the home callback "is called on every `update()` while that page is shown" — **this was false**, and is almost certainly what led to the 1.4.1 `markDirty()` bug in the first place: the callback only runs when the screen is actually marked dirty (entering HOME, KB2 paging, an alert/status change, or an explicit `markDirty()` call), never on a hidden timer. Corrected everywhere, and cross-referenced from `markDirty()`'s own doc comment.
- Documented, for the first time, that only row 3 is cleared automatically before the home callback runs — rows 0-2 retain whatever the previously-shown screen (a submenu, the RTC modal, the brightness screen) last drew, and the callback must pad every row it writes to the full 20-column width to avoid leftover text merging with its own content. This was already the Quick Start example's actual behavior (every row padded with trailing spaces) but was never explained in prose, so it was easy to miss — exactly what happened in APA-CONTROLLER's own first attempt at a home screen.

### Changed

- Softened "right knob"/"left knob" wording throughout the docs to "KB1 (knob1)"/"KB2 (knob2)" as the primary identifiers, with one clear note (in `APALCDGUI.h`'s top comment, `README.md`, and `docs/API.md`'s pin table) that physical left/right position is specific to the APA Devices HMI board v1.0's wiring — a different board can wire the two encoders to opposite physical positions, so knobs should be identified by function (KB1 navigates, KB2 edits), not by side.

## [1.4.1] — 2026-09-20

### Fixed

- `examples/04_rtc`: the home screen's "live clock" never actually refreshed on its own — the library only redraws HOME when `markDirty()` is called, and the example never called it, so the clock (and the simulated pH/ORP readings) froze after the first draw until the operator touched an encoder. Added a 1-second `markDirty()` tick, skipped while a submenu is open so it doesn't force needless redraws of whatever the operator is editing.
- `examples/04_rtc`: added an explicit `#include <DS3231.h>` before `#include <APALCDGUI.h>`, matching the requirement already documented in `APALCDGUI.h`'s own header comment. Relying solely on the conditional `#include` buried inside `APALCDGUI.h` caused build tools that resolve dependencies by scanning a sketch's own top-level includes (e.g. PlatformIO's Library Dependency Finder) to miss that DS3231 is needed at all, producing a `DS3231.h: No such file` error even with correct `build_flags`/`lib_deps`.
- `examples/04_rtc`: `buf[21]` in `drawHome()` was one byte too small for its worst-case content (`int16_t` at 6 chars + `dtostrf` output + fixed text + NUL = 22); widened to `buf[22]`.
- `keywords.txt`: the 1.2.0 timer-screen additions (`addTimerScreen`, `getTimerStart`, `getTimerEnd`, `isTimerEnabled`, `APA_LCD_MAX_TIMERS`, `APA_LCD_TIMER_EEPROM_ADDR`) were implemented and documented but never actually added to this file — added now.

## [1.4.0] — 2026-06-05

### Added

- `setStatusIndicator(char c)` / `clearStatusIndicator()` — show a single-character status indicator `[c]` in cols 17–19 row 2 when no passive alert is pending. Alert indicators always take priority: `[!]` > `[*]` > `[i]` > status indicator > blank. SRAM cost: 1 byte. Intended use: external libraries set e.g. `'M'` for pump manual-mode indication.
- `getTimerTotalMinutes()` — returns the sum of all enabled timer slot durations in minutes. Used as a `dailyTargetCb` bridge for APAPUMP: `pump.begin(scheduleActive, nullptr, []() { return gui.getTimerTotalMinutes(); })`

## [1.3.0] — 2026-06-02

### Added

- Scrollable timer list: `APA_LCD_MAX_TIMERS` now supports up to 6 slots (previously fixed at 3)
- Viewport scrolling: LCD shows 3 slots at a time; rotating KB2 past the visible window scrolls the list automatically
- Scroll indicators: ↑ at col 19 row 0 when slots exist above the viewport; ↓ at col 19 row 1 when slots exist below
- `viewTop` packed into existing `_timerBits` byte (3 bits, zero SRAM cost)
- Auto-advance after editing the last visible slot scrolls the viewport to keep the next slot in view

### Changed

- `APA_LCD_MAX_TIMERS` default remains 3; define it as up to 6 before `#include` to use more slots
- EEPROM timer area scales automatically: `2 × APA_LCD_MAX_TIMERS + 1` bytes starting at `APA_LCD_TIMER_EEPROM_ADDR` (13 bytes for 6 slots vs 7 bytes for 3)
- Entering the timer screen always resets the viewport to slot 1 (top of list)
- License changed from MIT to dual license: free for personal/educational/hobby use; commercial use requires a separate written license (contact [kecup@vazac.eu](mailto:kecup@vazac.eu))
- Logo added to README, centered; README version badge corrected

## [1.2.3] — 2026-06-02

### Changed

- Added logo image to README (`extras/apalcdgui.png`, 600 px wide)
- Fixed README version badge URL — was showing 1.2.0 instead of the current version

## [1.2.2] — 2026-06-01

### Added

- `ST_FLASH_ACTION` state: pressing KB2 on an ACTION field now flashes `►` on that row for 300 ms before firing the callback, giving the same click-confirmation feedback as SAVE and BACK
- Cursor convention now consistent across all interactive elements: `>` = pointer (where cursor is), `►` = click confirmed (action in progress)

### Fixed

- Brightness gesture now requires KB1 to be held for 800 ms before rotation activates brightness adjust; previously any rotation while KB1 was held immediately entered brightness mode, causing accidental triggers during normal navigation
- ACTION field cursor advances to SAVE after the flash, matching the commit behaviour of editable fields
- `mega/02_alerts` example: home screen incorrectly said "KB1 long" for the gesture that clears passive alerts — corrected to "KB2 long"
- `mega/02_alerts` example: active alert trigger functions now show a `showMessage` overlay ("Alert N queued / Go HOME to ACK") so the operator has immediate feedback that the alert was posted
- `mega/01_8screens` example: `platformio.ini` was missing `build_flags = -DAPA_LCD_MAX_SCREENS=8`; left screens were silently dropped and CCW rotation did nothing

## [1.2.1] — 2026-06-01

### Fixed

- Backlight brightness mode now activates immediately at the 800 ms KB1 long-press threshold, showing the brightness screen before any rotation is detected (previously the screen only appeared after the first encoder click)
- Timer screen cursor now shows `>` in navigation mode and `►` only during active field editing, consistent with regular menu screens
- Row 3 content from the timer screen ("Total … SAVE") and brightness screen no longer lingers on the home screen after returning; `_renderHome` clears row 3 before calling the user callback
- KB1 cancel in timer edit now correctly restores both the start and end slot to their pre-edit values when pressing KB1 after the start time was already committed
- `_stateBrightness` now calls `_touchInput()` on rotation so the menu timeout is properly reset during brightness adjustment
- Dead else-branch removed from `_renderActionBar` (`_scrPos == 0` is unreachable in that context)
- `pgbuf[4]` in `_renderHome` widened to `pgbuf[8]` to cover the full `uint8_t` range when `APA_LCD_MAX_HOME_SCREENS` > 9
- `showMessage()` documentation corrected: covers rows 0 and 1 (not rows 1 and 2), and blanks all four rows

## [1.2.0] — 2026-06-01

### Added

- Timer schedule screen: `addTimerScreen(side, onSave)` registers an inline on/off schedule screen with up to `APA_LCD_MAX_TIMERS` (default 3) time slots
- Each timer slot stores a start and end time in 30-minute steps (00:00–23:30); both at 00:00 means disabled
- `getTimerStart(i)` / `getTimerEnd(i)` return minutes from midnight (0–1410) for pump/light control logic
- `isTimerEnabled(i)` returns true when a slot has a non-zero start or end time
- Timer data auto-loaded from EEPROM on `begin()` and auto-saved to EEPROM when operator presses SAVE — no callback required for basic use
- Optional `onSave` callback fires after each SAVE press for immediate application-side response
- `APA_LCD_MAX_TIMERS` define (default 3) controls slot count — override before `#include`
- `APA_LCD_TIMER_EEPROM_ADDR` define (default 502) sets the 7-byte EEPROM block address
- Two new states: `ST_TIMER` (cursor navigation) and `ST_TIMER_EDIT` (inline field editing)
- `isEditActive()` now returns true in `ST_TIMER_EDIT`
- New example `examples/06_timers/` — timer screen with pump schedule control loop
- `keywords.txt` updated: `addTimerScreen`, `getTimerStart`, `getTimerEnd`, `isTimerEnabled`, `APA_LCD_MAX_TIMERS`, `APA_LCD_TIMER_EEPROM_ADDR`

### Fixed

- KB2 (left knob) rotation on the home screen now wakes the backlight regardless of home page count — previously `_touchInput()` was only called when `_nHomeCbs > 1`, so on single-page setups KB2 rotation did not restore brightness from DIM or OFF

### Changed

- `APALCDGUI_VERSION` bumped to `"1.2.0"`
- State count: 9 → 11
- EEPROM footprint: +7 bytes at address 502–508 (timer schedule)

---

## [1.1.6] — 2026-05-31

### Added

- `keywords.txt` — IDE keyword colouring for all public methods, types, and constants

### Fixed

- `library.properties` `sentence` and `paragraph` trailing periods removed — Arduino Library Manager appends its own period; double period was appearing in the registry

### Changed

- `APALCDGUI_VERSION` bumped to `"1.1.6"`

---

## [1.1.5] — 2026-05-31

### Added

- `examples/05_multi_home/` — three-page scrollable home screen example; demonstrates `addHomeScreen()`, automatic page indicator, and the column 17–19 layout constraint across all 6 field types and 8 screens

### Changed

- `APALCDGUI_VERSION` bumped to `"1.1.5"`
- Platform Verification table in README updated from 02_8screens to 05_multi_home numbers

---

## [1.1.4] — 2026-05-31

### Added

- Multiple home screen pages: `addHomeScreen(fn)` — call multiple times to register up to `APA_LCD_MAX_HOME_SCREENS` (default 4) pages; KB2 rotation on HOME cycles between them
- Automatic page indicator at row 3 cols 17–19: the library draws `n/N` after the home callback returns when more than one page is registered — no user code required
- `setHomeCallback(fn)` unchanged as an alias for `addHomeScreen()` — existing single-page sketches compile and run without modification
- `currentHomePage()` / `homePageCount()` query getters added
- `APA_LCD_MAX_HOME_SCREENS` compile-time capacity define (default 4)
- Author attribution added to `README.md` and `docs/API.md`
- `APALCDGUI_VERSION` bumped to `"1.1.4"`

---

## [1.1.3] — 2026-05-31

### Fixed

- Active alert queue: `postActiveAlert()` now resets `_alertHead` to the new slot when the queue was previously empty — prevents stale head from causing `_renderAlertScreen()` to display from a wrong (freed) slot after all alerts were acknowledged
- `showMessage()` — added `const __FlashStringHelper*` overload; internal call `showMessage("Settings saved!")` changed to `showMessage(F("Settings saved!"))` — saves 16 bytes of SRAM on AVR (string literal no longer copied to data segment)
- 4 × `char blank[21]; memset(...)` stack allocations replaced with `_rowWrite(r, "")` — `_rowWrite` already space-pads to COLS, so an empty string produces an identical blank row with no buffer needed
- Custom character slot comment in header corrected: slots 0–6 are library-internal (slot 6 ↓ is used by `_renderActionBar` for the first-screen navigation indicator); only slot 7 is free for user characters
- `APALCDGUI_VERSION` bumped to `"1.1.3"`

---

## [1.1.2] — 2026-05-31

### Added

- `examples/04_rtc/04_rtc.ino` — DS3231 RTC modal example with live clock on home screen
- `examples/02_8screens/02_8screens.ino` — enhanced to demonstrate all 6 field types: `fieldBool` added to L-1 (CHOICE + CHOICE + BOOL), `fieldReadonly` and `fieldAction` already present in later screens

### Fixed

- DS3231 integration now uses explicit build flag `-DAPA_LCD_USE_DS3231` (PlatformIO `build_flags` / Arduino IDE `#define` before `#include`) — the previous include-order approach failed in PlatformIO because `APALCDGUI.cpp` is compiled in a separate translation unit and cannot see the sketch's includes
- RTC modal gesture changed to 800 ms both-buttons hold (`APALCDGUI_LONG_PRESS_MS`) — the previous 200 ms threshold (`APALCDGUI_BOTH_PRESS_MS`) fired too easily during normal navigation; `_bothFired` flag prevents double-fire against individual long-press callbacks
- RTC modal UX redesigned: TIME screen → SAVE → DATE screen → SAVE (write all, return HOME) sequential flow; BACK on DATE returns to TIME; BACK on TIME discards everything; removed Knob1 sub-screen toggle which was unreliable in practice
- RTC cursor indicator: single ↑ below selected field only (slot 5); all other positions blank — previous design showed ↑ on every unselected field and ↓ on the selected one, which operators found confusing

### Changed

- Example folder restructured: flat `examples/01_minimal`, `02_8screens`, `03_alerts`, `04_rtc` — replaces the `examples/mega/` category subfolder which caused Arduino IDE and GitHub to hide the sketches behind an extra navigation level
- All 4 examples updated with platform-neutral wiring notes (removed "Arduino Mega 2560" from sketch titles and wiring tables where not strictly necessary)

---

## [1.1.1] — 2026-05-30

### Added

- `fieldBool()` — on/off toggle field; shows `" ON "` / `"OFF "`, rotate to preview, press to commit
- `fieldAction()` — button field; shows `"STRT"` when action is set, `"-no-"` when nullptr; optional `confirm=true` adds full-screen confirmation prompt (KB1=NO, KB2=YES) before firing the callback
- Variable field count per screen: `addScreen()` now accepts 1, 2, or 3 fields via overloads
- `CONFIRM` state (9th state) for `fieldAction(confirm=true)` — press KB1 to cancel, KB2 to execute
- Screen title parameter on `addScreen()` — optional `const __FlashStringHelper*` shown on row 2 when no `setMenuRow2Callback` is registered
- `setMenuRow2Callback()` — live-data callback drawn on row 2 of every 1- and 2-field screen (cols 0–16)
- `markDirty()` — force a full LCD redraw on the next `update()` when application data changes outside a user edit
- `currentScreen()` — returns 0 (HOME), +N (right screen N), or -N (left screen N)
- `getBrightness()` — returns current backlight PWM level (0–255)
- `fieldReadonly()` now skips the cursor automatically — knob2 jumps straight to BACK / SAVE
- `CC_DEGREE` constant (slot 4) documented and exported — use `lcd.write(CC_DEGREE)` in home callback for ° symbol

### Fixed

- `EEPROM.update()` is AVR-only — ESP32 and ESP8266 now use `EEPROM.write()` + `EEPROM.commit()` via `#if defined(ESP32) || defined(ESP8266)` guard in `_saveEEPROM()`
- `vbuf` buffer in `_drawField()` enlarged from 5 to 8 bytes — `snprintf` with `%4d` into `int16_t` worst case (`-32768`) overflowed the previous 5-byte buffer
- Alert screen `hdr` buffer enlarged from `COLS+1` to `COLS+4` — format string `"!! ALARM  [1 of %d] !"` produces 21 chars + NUL, overflowing the previous 21-byte buffer
- `(unsigned long)` cast on `uint32_t` uptime variable in 01_8screens example — `uint32_t` is `unsigned int` (not `unsigned long`) on ESP8266; `%lu` format triggered a compiler warning
- Private member comment for `_enc[2]` corrected: `[0]` is the right knob (KB1, navigation), `[1]` is the left knob (KB2, edit) — was reversed

### Changed

- `LiquidCrystal` is now a direct class member initialised in the constructor (no heap allocation, no `<new>` dependency)
- `library.properties` paragraph reworded to "Arduino-compatible boards (AVR, ESP32, ESP8266, STM32)" — removed platform-specific "Arduino Mega 2560" language
- `docs/API.md` completely rewritten — previous content described an obsolete I2C 16×2 prototype; new document covers the full v1.1.1 API
- `README.md` updated: Platform Verification table added with RAM/Flash numbers for all 5 supported platforms; "Understanding Field Factory Parameters" section added with annotated diagram and parameter table; 8 factual corrections (state count, knob direction labels, missing methods)
- Verified zero errors, zero warnings on all 5 supported platforms with `APA_LCD_MAX_SCREENS=8`:
  Mega 2560 (1 678 B RAM / 19 446 B Flash), Uno (1 666 B / 17 546 B), ESP32 (23 916 B / 297 729 B), ESP8266 D1 Mini (30 536 B / 282 267 B), STM32 Bluepill (3 988 B / 36 800 B)

---

## [1.0.0] — 2026-05-27

### Added

- Parallel 4-bit LiquidCrystal driver for 20×4 LCD — replaces old I2C 16×2 prototype entirely
- Native quadrature ISR decoding for two PEC11R rotary encoders — 4-bit state machine, no library dependency
- Non-blocking 8-state machine: HOME, NAV, EDIT, FLASH_SAVE, FLASH_BACK, BRIGHTNESS, RTC_NAV, RTC_EDIT
- `begin()` with configurable pin defaults matching APA Devices HMI board v1.0
- `addScreen()` — register up to 4 submenu screens (configurable via `APA_LCD_MAX_SCREENS`)
- `setHomeCallback()` — user-supplied home screen draw function (v1.1+: multiple/scrolled dashboards)
- Factory functions: `fieldInt()`, `fieldFloat()`, `fieldChoice()`, `fieldAction()`, `fieldReadonly()`
- Two-tier alert system:
  - Passive (corner indicator): `postAlert()`, `clearAlert()`, `hasAlert()`
  - Active (home screen takeover, queue of 3): `postActiveAlert()`, `cancelActiveAlert()`, `hasActiveAlert()`, `activeAlertCount()`
- PWM backlight with ACTIVE → DIM → OFF stages; dim at 40% of off timeout
- Brightness adjusted via KB1-hold + knob1 rotate, persisted in EEPROM at address 500–501
- `setBacklightTimeout()`, `setBacklight()`, `setMenuTimeout()`
- Optional DS3231 RTC modal (compiled out if `DS3231.h` not included): inline HH:MM:SS and DD/MM/YYYY edit
- `setLongPressCallback()`, `setBothPressedCallback()`
- `showMessage()` / `clearMessage()` — timed overlay
- `isMenuActive()`, `isEditActive()` — state queries for user code
- 7 custom LCD characters: ► (EDIT cursor), → ← ↕ (navigation), ° (degree), ↑ ↓ (RTC cursor)
- `F()` macro throughout — all string literals in flash; `_fstr()` helper with `#ifdef __AVR__` guard
- EEPROM platform guards for ESP32 / ESP8266 (`EEPROM.begin()`, `EEPROM.commit()`)
- Verified clean compile (zero errors, zero warnings) on Mega 2560, Uno, ESP32
  - Mega: 708 B RAM (8.6%), 14430 B Flash (5.7%) for minimal example
