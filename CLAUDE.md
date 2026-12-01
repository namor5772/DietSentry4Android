# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

DietSentry4Android is a primarily-offline Android app for food/nutrition lookup, eaten-food logging, recipe-based foods, and daily weight tracking. Written in Kotlin with Jetpack Compose. Uses a bundled SQLite database (`app/src/main/assets/foods.db`) bootstrapped on first run.

A native **Windows C++ port** lives in `winport/` (Dear ImGui + D3D11 + SQLite + WinHTTP; build with `winport\build.bat`, see `winport/README.md`). It deliberately mirrors the Kotlin code structure — when changing app behaviour here, make the matching change in the corresponding `winport/src/screens_*.cpp` / `db.cpp` file, and vice versa. The two apps share the same `foods.db` schema and description-marker conventions; keep them compatible.

A native **macOS C++ port** lives in `macport/` (Dear ImGui + Metal/AppKit + SQLite + libcurl; build with `macport/build.sh`, see `macport/README.md`). It mirrors `winport/` file-for-file: most `src/` files are byte-identical copies, with platform-specific counterparts only for `main.mm`, `imageutil.mm`, `util.cpp`, `db.cpp`, `anthropic.cpp` (transport), and `screens_utilities.cpp` (folder picker). ImGui/SQLite/json vendor code is compiled from `winport/vendor` (single pinned copy), and app assets come from `winport/assets` at build time. Behaviour changes must be applied to all three: Android, `winport/`, `macport/`. One deliberate Android-only divergence (2026-08-14): the Android Utilities screen dropped the exchange-folder flow entirely (`Export db` / `Import db` / `Export csv`, the SAF folder picker, and the tree-URI helpers) because Android's folder-tree picker cannot reach cloud DocumentsProviders like OneDrive — and OneDrive additionally refuses saves even in the single-file picker (opens work, creates don't; live-tested). Android instead has `Share db…` / `Share csv…` (`ACTION_SEND` via a `FileProvider` over `cacheDir/shared/` — the only route into OneDrive) and `Import db from…` (SAF `OpenDocument` with a SQLite-magic-header check before the live database is replaced). `Overwrite db…` (2026-08-17) also uses SAF `OpenDocument`, but on an *existing* `.db` file, and streams the live database over it with a truncating `openOutputStream(uri, "wt")` (falling back to `"rwt"`; never a non-truncating mode) — an in-place modification, so OneDrive keeps the name instead of numbering it `foods 1.db`. Live-tested 2026-08-17: OneDrive's provider **accepts** this write even though it refuses picker creates, so it is the phone → OneDrive route. The confirm dialog reports `DocumentsContract.Document.FLAG_SUPPORTS_WRITE`, only `.db`/SQLite targets are accepted, success updates the `Db last shared/overwritten` stamp (Share db… updates the same stamp), and debug builds log under tag `OverwriteDb`. The picked document is remembered after a successful write (`takePersistableUriPermission` read+write; URI + display name in prefs `KEY_OVERWRITE_DB_URI` / `KEY_OVERWRITE_DB_NAME`) so later taps skip the picker and open the confirm dialog directly (`Change file…` re-picks); the target is forgotten — and its permission released — if the grant is gone, the document is no longer queryable, or a write fails with `SecurityException`/`FileNotFoundException`. The desktop ports keep the exchange-folder flow in `screens_utilities.cpp` — their exchange folder is a plain filesystem path that can point at a locally synced cloud folder — so the three Utilities screens intentionally do not mirror each other here.

**Desktop keyboard navigation (both C++ ports, 2026-08-17).** ImGui keyboard nav is on (`ImGuiConfigFlags_NavEnableKeyboard`) and the shared UI layer makes it work end to end: Tab/Shift+Tab in visual order (`ui::topBar` submits its actions left→right on purpose), a visible purple focus ring (`ImGuiCol_NavCursor`), Enter/Space activate, Escape closes the top-most modal (`beginDialog` and the pickers handle it — ImGui itself only auto-closes non-modal popups) or goes back a screen. Conventions to keep it working: any custom hit-target is submitted with `ui::navHitTarget()` (an `InvisibleButton` with `ImGuiButtonFlags_EnableNav` — InvisibleButton is *excluded* from nav by default — and ImGui's own expanded ring suppressed) and draws `ui::focusRing()` after painting its background, so exactly one compact ring shows; `ui::virtualList` owns each row's hit-target (`draw(i, w, pressed)` — never test `IsItemClicked()` yourself, it is mouse-only), is nav-flattened, exposes exactly one Tab stop and overscans a few rows so arrows scroll; scroll children that contain controls need `ImGuiChildFlags_NavFlattened`, read-only text regions use `ui::beginTextScroll/endTextScroll`; destructive dialogs call `ui::dialogNoDefaultFocus()` after `beginDialog` so a second Enter cannot delete; `App::endFrameKeyboardNav()` (called by both mains after the screen draws) drops a focus id that no longer exists so Tab restarts from the first control after a screen change — but only once the id has been dead at the end of two consecutive frames, because a closing popup hands focus back to its opener (combo, date button) after that control was already drawn; both mains set `io.ConfigNavEscapeClearFocusItem = false` because ImGui's default reaction to an Escape nothing consumes (our Back key at the root screen, or on any screen with a focused control) is to clear the focused item while leaving the cursor flag on, after which Tab has no item to step from and is dead until an arrow key or the mouse is used. **Quitting from the keyboard**: Escape never quits — on the root Foods Table `onBack` deliberately returns true, so a stray extra press stays harmless — instead `App::pollGlobalShortcuts()` (shared `ui.cpp`, called by both mains right after `endFrameKeyboardNav()`) polls the exact chord `ImGuiMod_Ctrl | ImGuiKey_Q` with a plain `IsKeyChordPressed` (no routing, so it fires whichever window has focus, inside modals and while a text field is mid-edit) and sets `App::quitRequested`, which each main already turns into a clean exit (Windows: leaves the frame loop → `db.close()` → shutdown; macOS: `[NSApp terminate:]`). ImGui maps the Cmd key to `ImGuiMod_Ctrl` on macOS, so the one chord is Ctrl+Q on Windows and Cmd+Q on the Mac (where the app menu's *Quit DietSentry* item normally handles Cmd+Q first); Alt+F4 / the close button keep working (verified 2026-08-17 on Windows: Ctrl+Q at the root, on a sub-screen, with the help sheet open and mid-edit; Ctrl+Shift+Q does nothing). Test hooks: `DIETSENTRY_AUTONAV=<route>` and `DIETSENTRY_DATA_DIR=<folder>` (isolated foods.db/prefs); on Windows the app can be driven without focus by posting `WM_KEYDOWN/WM_KEYUP/WM_CHAR` to its window and captured with `PrintWindow`; the ImGui Win32 backend reads modifiers from the app thread's key state (`GetKeyState`), so a modifier chord (Shift+Tab, Ctrl+Q) is posted by `AttachThreadInput` to the app's thread, `SetKeyboardState` with the modifier bit set, posting the key, waiting a few frames, then clearing the state (`SendInput`/`keybd_event` would need the window in the foreground; Alt+F4 is `WM_SYSKEYDOWN VK_F4` with lParam bit 29). Gotcha when scripting text fields: Tab *into* an `InputText` already starts editing (ImGui activates it `FromTabbing`), so a posted Enter right after Tab *finishes* that edit rather than starting one — type straight away, or Enter twice; on macOS (verified 2026-08-17 with the app frontmost) real HID key events posted with `CGEventPost` go through AppKit → `imgui_impl_osx.mm` unchanged — Tab/Shift+Tab/Escape/Return are not swallowed (`interpretKeyEvents:` only turns them into no-op `insertTab:`/`insertBacktab:`/`cancelOperation:` selectors, plus an `insertText:` of `\r` for Return that ImGui filters out) — and `screencapture -l <windowid>` captures the window (both need the Terminal's Accessibility / Screen Recording permission).

The only network usage is the optional **Add Food using AI** screen, which calls Anthropic's Messages API directly (`api.anthropic.com`) when the user supplies their own API key. Manifest carries `INTERNET` for that path; nothing else hits the network.

## Build commands

```bash
./gradlew assembleDebug   # Build debug APK
./gradlew test            # Run unit tests
```

Always run `./gradlew assembleDebug` after non-trivial code changes to catch compile errors.

## Architecture

**Single-activity Compose app** — `MainActivity.kt` (~6460 lines) contains all navigation routes, screen composables, dialogs, daily totals aggregation, CSV export, markdown help rendering, and the Anthropic API client. There is no MVVM/MVI layer; screens call `DatabaseHelper` directly. There is also no separate networking layer — the AI screen uses `HttpURLConnection` + `org.json` inline.

**Key files** (all under `app/src/main/java/au/dietsentry/myapplication/`):
- `MainActivity.kt` — NavHost with 11 routes: foodSearch, eatenLog, editFood, copyFood, insertFood, addFoodByJson, addFoodByAi, addRecipe, copyRecipe, editRecipe, utilities
- `DatabaseHelper.kt` — Singleton SQLite helper with CRUD for Foods, Eaten, Recipe, Weight tables; schema migration guards; cursor-to-model mapping; database import/export via streams
- `Food.kt`, `EatenFood.kt`, `RecipeItem.kt`, `WeightEntry.kt` — Data model classes
- `FoodList.kt`, `RecipeList.kt` — LazyColumn composables for food/recipe display
- `NumberFormatUtils.kt` — Locale-aware decimal formatting
- `ToastUtils.kt` — Custom toast helper

**Bundled assets** (under `app/src/main/assets/`):
- `foods.db` — SQLite seed database (Foods table; full schema in `DatabaseHelper.kt`)
- `NIPsysprompt.txt` — system prompt for the AI NIP-extraction mode (FSANZ Std 1.2.8 / Schedules 11–12 + JSON output schema)
- `GenericSysprompt.txt` — base system prompt for the AI general-chat mode (when NIP mode is off)
- `GenericSysprompt_websearch.txt` — additional clause appended to `GenericSysprompt.txt` when the web-search toggle is on; instructs Claude to use `web_search` for time/date/recent-events queries

## Food type conventions

These conventions are load-bearing throughout the codebase (search, display, recipe logic):
- **Solid food**: description does NOT end with ` mL` or ` mL#`; nutrients per 100 g
- **Liquid food**: description ends with ` mL` or ` mL#`; nutrients per 100 mL
- **Converted liquid-to-solid**: description contains `{density=...g/mL}`
- **Recipe food**: description ends with ` {recipe=<weight>g}`; nutrients per 100 g derived from ingredients. The marker is a promise that matching rows exist in the `Recipe` table (`Recipe.FoodId` = the recipe's FoodId; `FoodId = 0` rows are a recipe under construction, `CopyFg = 1` rows are editing copies) — only the recipe flows (manual Add/Copy Recipe, Recipe JSON) may create it. The plain-food JSON path strips a stray marker (`normalizeNonRecipeDescription`) and the NIP system prompt forbids it, so a NIP reply can never become an ingredient-less phantom recipe.
- **AI-generated food**: description ends with ` (AI) #` (solid) or ` (AI) mL#` (liquid). The system prompt enforces these suffixes so AI-sourced rows are easy to spot/filter in the Foods Table.

## Eaten Table selection panel

With `Daily totals` unticked, selecting a log entry opens `EatenSelectionPanel` with three buttons: `Edit`, `Copy`, `Delete` (2026-11-11 added `Copy`). `Copy` has no dialog: it calls `DatabaseHelper.copyEatenFood(eatenFood, System.currentTimeMillis())` (desktop: `Db::copyEatenFood` in each port's `db.cpp`, called from the shared `screens_eaten.cpp`), which inserts a new `Eaten` row from the *selected row's own stored values* — `FoodDescription`, `AmountEaten` and the already-scaled nutrient totals — with `DateEaten`/`TimeEaten`/`EatenTs` set to now. It never re-reads the Foods table, so it works for foods since edited or deleted and needs no schema change. Afterwards the list is reloaded, the panel closes and a toast says `Copied with time stamp now` (`Copy failed` on error). The in-app Eaten Table help (the Kotlin raw string in `MainActivity.kt` and the identical `helptexts.cpp` in both ports) describes all three buttons — keep the three in step when the panel changes.

## Database rules

- **Do NOT change database schema, table names, or column names** unless explicitly asked.
- If a feature needs additional data, first propose using the existing schema or in-memory calculation.
- If a schema change is truly necessary, present a migration plan before editing code.

## AI integration (Add Food using AI screen)

- **API client**: a single `suspend fun callAnthropicApi` in `MainActivity.kt` POSTs to `https://api.anthropic.com/v1/messages` via `HttpURLConnection`. JSON via `org.json`. No new third-party libraries.
- **Persistence**: API key, selected model, web-search toggle, and NIP-mode toggle live in `SharedPreferences` (`PREFS_NAME`) under keys `KEY_ANTHROPIC_API_KEY`, `KEY_ANTHROPIC_MODEL`, `KEY_AI_WEB_SEARCH`, `KEY_AI_USE_NIP_PROMPT`. Default model is `claude-sonnet-5-5`; the pickable models are `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, and `claude-haiku-5-5` (previous IDs stay in the pricing/thinking tables so a saved selection keeps working). All 5.x models run adaptive thinking when the `thinking` field is omitted, and each accepts a different off switch, so the request builder maps the extended-thinking toggle's off position per model via `ThinkingOff`: `{type: "disabled"}` (Haiku 5.5, Opus 5, Sonnet 5), `{type: "between_tools"}` (Sonnet 5.5 — `disabled` is a 400 there), or `thinking` omitted plus `output_config: {effort: "low"}` (Fable 5.2 / 5.1, Opus 5.5 — thinking cannot be disabled; any explicit `disabled` is a 400). Toggle on sends `{type: "adaptive", display: "summarized"}` on every supported model. A `stop_reason` of `refusal` (HTTP 200, empty content, `stop_details`) is surfaced as an error with the API's explanation rather than a blank reply. Both desktop ports mirror this (`anthropic.cpp` `thinkingOffMode`, `AiPricing::cacheReadMultiplier`).
- **System prompts** are picked at request-build time:
  - **NIP mode ON** (default): single `system` string from `NIPsysprompt.txt`. Claude calls the `lookup_food` tool when it needs a specific food's nutrients; no CSV attachment.
  - **NIP mode OFF**: a single short general-assistant string built by `buildGeneralSystemPrompt(enableWebSearch)`. No knowledge base, no caching.
- **Server tools**: web search (`web_search_20250305`, `max_uses: 5`) is added to the `tools` array when the toggle is on. The tool ID is GA so no `anthropic-beta` header is needed. Code execution is not wired in.
- **Auto-pump to Json screen**: when NIP mode is on and a reply contains both `{` and `}`, the reply is stashed in the top-level `sessionPrefilledJson` var and the AI screen calls `navController.navigate("addFoodByJson")`. `AddFoodByJsonScreen` consumes the var inside its `rememberSaveable` initializer. On Confirm, the screen calls `popBackStack("foodSearch", inclusive = false)` so both manual and AI entry paths land on the Foods Table with the new food highlighted.
- **Image attachments**: `ActivityResultContracts.PickMultipleVisualMedia()` for the picker; `loadImageForAi` downsizes via `inSampleSize` to ≤1568 px before JPEG-encoding and base64-stuffing into the request.
- **Diagnostics**: `Log.d("AnthropicRequest", body)` and `Log.d("AnthropicResponse", text)` are emitted on every call. Useful with `adb logcat -s AnthropicRequest:D AnthropicResponse:D`. These should be stripped before any release build (they leak request bodies, including message text and image payloads, to logcat).
- **Cost note**: per-turn input cost scales with conversation messages and any `lookup_food` tool-call rounds. Plus ~$0.01 per web search tool invocation. `AiPricing` carries list prices per model and a per-model cache-read multiplier (Fable 5.2 — $8 / $40 per MTok, down from Fable 5.1's $10 / $50 — reads cache at 2.5% of input, Opus 5.5 at 5%, everything else at 10%); cache writes are 1.25x input on every model. Haiku 5.5's 5x dearer rate card for prompts over 100K tokens is deliberately ignored — this app's prompts never approach that.

## Coding guidelines

- Follow existing patterns: reuse `Food`, `EatenFood`, etc. instead of creating duplicates.
- Match the style of existing Composables for look and feel.
- Do not introduce new third-party libraries without asking.
- Do not add new build tools or scripts without explicit instructions.
- Keep changes scoped to the requested task.
- When formatting nutritional info, align with `FoodSearchScreen` style — two-column label/value layouts with right-aligned numbers.
- Line endings: `.gitattributes` stores every text file as LF in the repo **and** checks it out as LF on every platform (`* text=auto eol=lf`), so the Windows and macOS clones are byte-identical; only `*.bat`/`*.cmd` are CRLF, and `*.db`/`*.jar`/images are `binary`. Write LF when creating files. Never commit EOL-only rewrites — if a diff looks like a whole-file change, check `git diff -w` / `git ls-files --eol` first.

## UI preservation

- Existing features must keep working after changes. New options/flags should default to current behavior.
- `reference-MAUI/` (when present) is the MAUI reference app for UI/behavior parity — treat as read-only.

## Tech stack versions

- Gradle 9.6.1, AGP 9.5.1, Kotlin 2.3.10
- compileSdk/minSdk/targetSdk: 36, JVM target: 11
- Compose BOM 2026.01.01, Navigation Compose 2.9.7, Material 3
- commonmark 0.27.1 (markdown rendering with autolink, GFM tables, strikethrough, task lists)
- Java standard library only for AI networking (`HttpURLConnection`, `org.json`); no OkHttp, Retrofit, or Anthropic SDK dependency
