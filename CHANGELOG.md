# Changelog

Versions before this file predate it; their contents are in the repo's
git history.

## 0.17.0 — 2026-12-28

- `CommandOverride` gains `set_by`: the plugin that made a phrase edit, absent for the person's.
  A plugin's override or added phrase is for its own commands: the platform
  refuses one for another plugin's, and a plugin removes only the edits it
  made. The newest edit of a command is the one it is said by.
- Deleting, resetting or replacing a voice command the plugin did not make
  needs the new `commands.manage` privilege.
- `_platform.selection.picked` is delivered to the plugin whose list it was,
  no longer to every subscriber.

## 0.16.0 — 2026-11-06

- `OutputAttention` (`"polite"` | `"interrupt"`) and `attention` on the output state: the one value the platform computes for how much a document may claim the person's attention, read by every renderer.
- `recognition.bias.set` / `apply`: the strength is capped at 32 (documented on the request).
- Selections belong to the plugin that set them. `methods.selectionSet`
  opens a window only on a channel the plugin created (another plugin's,
  a platform window, or one that does not exist is refused), and with no
  `channel` it opens no window at all (it used to open `main`). Each plugin
  has its own list; one plugin's set no longer replaces another's.
- `selectionPick({ index, owner })`: `owner` names whose list to answer
  (default the caller's own). Answering another plugin's list needs the
  `dispatch` privilege and the person's dispatch grant to that plugin.
- `methods.selectionClear({ owner })` (`selection.clear`): end the plugin's
  own selection without a pick and close its window.
- `SelectionPickedEventParams` gains `plugin_id` (whose list) and
  `picked_by` (who answered it).

## 0.15.0 — 2026-11-06

Not tagged on its own: released together with 0.16.0.

- `methods.hudFocus({ channel })` (`hud.focus`): give the keyboard to one of the plugin's own HUD cards or windows.
- `run_id` on the pipeline run's events (started, stopped, transcript, error) and on the `on_transcript` request, so a plugin can tell one run of a pipeline from the next.
- `onStop(async () => …)`: the plugin's cleanup before the platform stops
  it (switched off, removed, restarted for a new build or a lost
  capability, the app quitting). It runs with the connection still open,
  so it may call the platform, and when it settles the new `on_stop`
  request (`HookOnStop`) is answered. The platform waits at most 5 s (2 s
  at quit). A plugin that does not register it is stopped as before.

## 0.14.0 — 2026-10-28

- New log-event constants for changes a person (or a plugin acting for
  them) makes to their own commands and lists: `command.user_created`,
  `command.user_modified`, `command.user_deleted`,
  `state.collection_created` and `state.collection_deleted`. Each names who
  made the change; the content is redacted unless log recording is on.
- The harness tests find the helloworld plugin under its `.exe` name on
  Windows.

## 0.13.0 — 2026-10-25

- New log-event constants: `plugin.restarted` (cause, backoff and restart
  count), `plugin.restart_budget_exhausted`, and `stage.respawned` (a
  pipeline stage started afresh instead of reused, with the reason).
  `state.ttl_swept` is now emitted at Info, once per collection a TTL sweep
  removed records from.
- A window's frame source can now be `assumed`: the platform cannot see the
  window (the focused window on GNOME Wayland) and gives its display's
  visible bounds, so its geometry is not a fact.
- Generated docs: `commands.resolve`'s `collections` narrows completions to
  commands stored in the named command-set collections; Hyprland is named
  among the desktop sessions an operation cannot run on, and the platform
  profile's `session` field lists `hyprland`.

## 0.12.0 — 2026-10-21

Pages, part two: the old names are gone.

- Breaking: the deprecated `settingsTab` and `SettingsTabFn` are removed;
  register a page with `plugin.page(key, fn)` / `PageFn`.
- The manifest declares a plugin's pages as `implements.pages` (was
  `implements.settings_tabs`, now refused with the rename named).

## 0.11.0 — 2026-10-21

Pages: a plugin's own screens are registered as pages.

- `plugin.page(key, fn)` and `PageFn` register a renderer for one of the
  plugin's own pages. `settingsTab` and `SettingsTabFn` are deprecated
  aliases and will be removed in the next release, when the manifest's
  `implements.settings_tabs` becomes `implements.pages`.

## 0.10.0 — 2026-10-20

Re-decodes can target the dictation stages, and a run can record its audio.

- `RecognitionRedecodeRequest.language`: the language a dictation stage's
  probe decodes in, as the live stage's `--language`. A command stage
  ignores it. The dictation stages (WhisperKit, whisper.cpp) can now be
  re-decoded through `recognition.redecode` too.
- `PipelinesRunRequest.record_to`: record a run's input audio into a folder
  of the caller's own data dir, one WAV per span plus a `manifest.jsonl`
  line each.

## 0.9.0 — 2026-10-20

Re-decodes can match the live recognizer, and report time, confidence and
grammar.

- `RedecodeItem.structured`: decode the item through the live structured
  grammar (the pattern DAG and union a recognition pipeline is seeded with)
  instead of the flat word list. The grammar is the platform's; set the
  flag to opt in.
- `RedecodeLine.decode_ms` and `RedecodeLine.word_margins`: the
  recognizer's time on the item and each decoded word's confidence margin.
  Both are absent on a failed line.
- `grammar_version` on the `recognition.redecode` and `pipelines.grammar`
  results: a content version of the structured grammar. They are equal for
  the same grammar, so a plugin caching re-decode results can key them by
  the grammar they were decoded under.

## 0.8.0 — 2026-10-19

Breaking: plugins no longer send raw messages to the host.

- Removed `controlSignal`. Use the operation for the effect: `hudShow` /
  `hudHide` for windows, `indicatorSet` for the recording indicator,
  `artifactDownload` for the plugin's own artifacts.
- Removed `control_message` from `OnActionResponse`. A handler that opens
  or closes a window calls `hudShow` / `hudHide` itself; return data in
  `result`. The platform ignores (and logs) a `control_message` from an
  older SDK.
- Removed `control_message` from `DispatchResult`, `SelectionPickResult`
  and `SessionEndCleanupResult`, and from the harness's `ActionResponse`.

## 0.7.0 — 2026-10-19

New surface; nothing removed.

- `indicatorSet({ state })` shows what input is doing on the recording
  indicator (the menu-bar or tray icon, and the floating pill).
  `IndicatorState` names what the input becomes, not any one plugin's modes:
  `"idle" | "input_text" | "input_action" | "listening" | "standby" |
  "processing" | "speaking" | "loading"`. It needs the `microphone`
  privilege, and a host that draws no indicator refuses it.
- `artifactDownload({ ref: "<plugin>/<artifact>" })` downloads one of the
  caller's own declared artifacts on the platform's downloader; progress is
  published to `_platform.model_download`. A ref naming another plugin's
  artifact, or a missing downloader, is an error.
- Prefer these to the raw `controlSignal` forms (`shell:icon:...`,
  `download_model:...`): the platform now refuses a raw icon state, and a
  later release removes `controlSignal`.

## 0.6.1 — 2026-10-18

Documentation only; no behaviour or type changes.

- `ResolveResult.sets_tags` and `clears_tags` are documented: they are the tags the
  resolve's commit applied, so a write the platform's policy refused, or
  one a hold ended before, is absent; a preview reports what committing
  would set and clear.
- `cancels_bridge` is documented as the platform now reads it: a command of two or
  more words that opens with a literal word interrupts a held part-way
  match without it; it matters for one-word cancel words like "over".

## 0.6.0 — 2026-10-18

### Transcript payload

- `PipelineTranscriptEventParams` gains `focused_app`, `focused_app_now` and
  `partial`. The platform always sent them; the declared type lacked them, so
  a plugin on the typed helper could not read them. The platform now builds
  the payload from the declared type, so the two cannot drift again.

### Handshake declared

- The handshake every SDK answers itself is now declared in the platform's
  protocol and so generated: `HookListMethods`, `HookListActionTypes`,
  `HookOnReady` constants, and the `ListMethodsResponse`,
  `ListActionTypesResponse` and `OnReadyRequest` types. The SDK registers
  its own handshake through those constants. `OnReadyRequest.platform` is
  the same `PlatformProfileResponse` type `platform.profile` returns.

## 0.5.0 — 2026-10-18

### Typed event subscription

- One generated helper per platform event, beside the call wrappers:
  `plugin.onAppFocused((evt) => { … })`, with `evt` typed
  `AppFocusedEventParams`. It ties the event's name to its generated
  payload type, so a renamed event or field fails to type-check, where a
  `plugin.on("_platform.app.focused", …)` listener compiled and heard
  nothing. An event with no payload, or a signal (its payload is advisory:
  re-read the state it announces), takes `() => …`. The helpers are a
  generated abstract class `Events` that `Plugin` extends.
  `onEffectDisplaced` stays the hand-written helper for its event.
- `on` and `onPattern` are unchanged, for other plugins' events and
  patterns.

## 0.4.0 — 2026-10-17

### Typed wrappers

- The generated wrappers are a generated abstract class `Methods` over
  `call`, and `Plugin` extends it, so `plugin.collectionGet(req)` and every
  other call site is unchanged. They are no longer patched onto
  `Plugin.prototype`, which overwrote a same-named member of `Plugin`'s
  own without a word. `methodsOver(caller)` gives the same wrappers over
  any `Caller`, such as a test's fake, with no transport.
- `plugin.withTimeout(ms)` returns the wrappers with `ms` as each call's
  timeout, in place of `call`'s 10 s default. Before, only a raw
  `call(method, params, timeoutMs)` could wait longer.

### Network

- A proxy connection that ends before the proxy answers `CONNECT` now
  rejects `dial()` and the proxied `fetch` with "branchkit proxy closed the
  connection during CONNECT". It used to wait for an answer that could not
  come, until the caller's own timeout or forever. The Go and Python SDKs
  already failed this way.
- Over a handed-off proxy channel (`BRANCHKIT_PROXY=fd://N`, Linux), a dial
  that gave up waiting for the channel's answer no longer leaves the next
  dial one answer behind. The late answer is read and discarded before the
  next ask, so every dial gets the connection that answers its own ask;
  before, it got the previous dial's, and so did every dial after it.

### World

- `DisplayInfo.is_primary`: whether a display is the system's main one (the
  menu bar's on macOS, the primary monitor on Windows, RandR's primary
  output on X11). False for every display where the system cannot say.

### Native

- `nativeCaretBounds`: where the caret is on screen in the focused text
  field (`text.caret`). Nothing for a password field or a field that
  cannot say; on Linux, X11 only.

### HUD

- `relative_to: "caret"`: a window above or below the line being typed,
  lined up with the text caret where it was when the window opened. Needs
  the `text.caret` privilege; otherwise, or where the caret cannot be
  read, on the display.
- Anchors cover the whole three-by-three grid: `"center-left"` and
  `"center-right"` join the seven there were.
- `hudCreateChannel` takes `relative_to` (`"display"`, the default,
  `"focused_window"` or `"pointer"`) and `offset` (`{ x, y }` in pixels),
  as the manifest's `hud_windows` do. Needs a platform that knows them.

### Listen

- A socket served through the platform's listener relay (Windows) now
  reports the client as its `remoteAddress` / `remotePort` /
  `remoteFamily`, so `req.socket.remoteAddress` is the client's, as it is
  on an inherited listener. The relay header is now `BKRELAY/2`, whose
  answer carries the peer (`OK <addr>`); a bare `OK` from an older platform
  is still accepted. Needs a platform that speaks version 2.

### Output

- `OutputStateRequest.draws_own_window`: publish a state for every other
  renderer (speech, the window's accessibility element) while the plugin
  keeps drawing its own window with `hud.push`; the platform draws nothing.

### Request stages (stage runtime)

- Added `serveRequests` / `serveRequestsOn` with the `RequestHandler` type
  (`./stage`): the fourth stage shape, one answer per request (a language
  model, a translator, a classifier). The capability declares
  `stage_type: "request"`; each `request {request_id, body}` gets exactly one
  `reply` with the same id, in arrival order, carrying the handler's answer as
  `body` or its error as `error`. A request with no id gets a non-fatal
  `bad_request` error event.

### Speech engines (stage runtime)

- Added `serveSpeechEngine` / `serveSpeechEngineOn` with the `SpeechEngine`
  interface and `SpeakCtx` (`./stage`): the third stage shape, a
  text-to-speech engine. Each `speak` request becomes an audio session the
  stage streams back (`start`, then `audio` per piece); the runtime keeps
  requests in order, cancels the one in progress the moment the platform
  sends its `audio_stop` (`cancelled`, `signal`), closes a queued one that is
  cancelled before it starts, and ends every utterance with exactly one
  `audio_stop`, after an `error` when `speak` rejects.
- A speech engine's chunk `timestamp_ms` is wall time here: JavaScript
  runtimes expose no absolute reading of the clock the platform stamps
  microphone audio with. The platform times what was heard from the audio
  sink's reports, so nothing depends on it.
- Generated: `Speak`, `PlaybackStarted`, `PlaybackEnded` and their event
  tags; `Capability.voices` with `VoiceInfo`.

### Device triggers

- Added `bindingsSetTriggers` (`TriggerDecl`, `TriggerKind`): a device plugin publishes
  the triggers it offers, each with a label, an optional heading (a layer)
  and whether it is a button or momentary. Settings lists them, bound or not,
  and binds any of them from a command picker as the user's own binding.
  Publish again when a device connects or goes away; the list is dropped when
  the plugin stops.
- Added `bindingsReport` and `bindingsSet` (`BindingsReportRequest`, `BindingsSetRequest`, `BindingEdit`, `BindingEdge`):
  a plugin that owns an input device makes its controls binding triggers,
  bound in the platform's table like hotkeys. It reports each press of one of
  its own triggers and the platform runs what it is bound to; it may set what
  its own triggers are bound to, and those edits run on its authority. The
  caller is always the source: neither call can name another plugin's
  triggers. Trigger names are the plugin's own (`"g2/button3"`), with the
  hotkey event words after them, plus the new `repeat`.

### Key bindings (breaking)

- Removed `keybindsRegister` and its `KeybindsRegisterRequest` / `KeybindsRegisterResult` /
  `RegistrySnapshot` / `RegistryEntry` types. The `keybinds.register` operation is gone: it let any plugin
  replace every hotkey on the machine. The platform now builds the hotkey
  table itself from the `_platform.bindings` collection and the user's edits
  in `_platform.binding_overrides`, and publishes the result as
  `_platform.bindings.active`. A plugin contributes a hotkey under
  `collection_data["_platform.bindings"]` (previously
  `collection_data.keybinds`, same shape).

### Pipeline

- `PipelineReader.readEvent` now rejects a stream that ends in the middle of
  a header (bytes but no trailing newline) with "wire: incomplete header (no
  trailing newline)" instead of returning `null`. `null` still means end of
  stream on a frame boundary. Truncation no longer reads as an orderly close,
  matching the Go and Python readers.
- `DisplayInfo` gains `is_asleep?: boolean`: the display is connected but in
  display sleep. Absent means awake.

## 0.3.0 — 2026-09-28

### D-Bus calls (Linux)

- `plugin.nativeDbusCall({ service, path, interface, method, args })` calls
  one D-Bus method the plugin declared in `requires.dbus.methods` and the user
  switched on. Linux only; elsewhere the call fails with "D-Bus exists only on
  Linux".

### Breaking: generated methods take one request object

- Every generated method that takes parameters now takes a single object,
  typed as its `<Method>Request` interface:
  `plugin.collectionFetch({ id, name })`, not `plugin.collectionFetch(id, name)`.
  Keys are the wire's snake_case names, the same spelling every response
  type already uses (`{ accepts_input: true }`). Positional order came from
  the schema, which is alphabetical, so it said nothing a caller could
  guess, and 62 methods had two or more parameters of one type that
  type-checked just as well swapped. A new optional field can be added later
  without breaking any caller. Methods with no parameters are unchanged.

### `**` in pattern listeners

- `onPattern` now takes `**`, zero or more whole segments, matching the
  platform's subscription grammar: `ext.acme.**` hears every depth under the
  vendor (the bare `ext.acme` included), and `_platform.**` every platform
  event. `*` is unchanged — exactly one segment. Wildcards are whole segments
  only, so `a**` stays literal text. Before this, a `**` pattern matched
  nothing but its own literal text. The matcher runs the platform's topic
  conformance table (a copy ships beside the tests), so it answers exactly
  what delivery does.

### Who sent this event

- `plugin.currentEventOrigin()` (and `getCurrentEventOrigin()`) returns an
  `EventOrigin` (`{source, onBehalfOf}`) for the event notification an `on`
  or `onPattern` listener is handling. The platform delivers every event a
  subscription matches, whoever emitted it, and until now a listener could
  not tell two senders of one event type apart. `source` is the emitter the
  platform authenticated (a plugin id, `_platform`, or a stage's name) and
  can be trusted; `onBehalfOf` is that emitter's own actor label, a claim by
  `source`. Same ambient shape as `currentCorrelation()`; empty in a request
  handler. A platform that does not send the sender leaves it empty.

## 0.2.0 — 2026-09-19

### The platform's `Action` is a type

`dispatch` — the call a plugin makes most — took raw JSON. It takes the
generated `Action` now, as do `commands.resolve`'s winner and tied
candidates, and the actions a delegated pipeline returns from
`on_transcript`. `Action` is an internally tagged union with a
self-recursive `sequence` variant, and it is rendered in full: no field
that carries an action is raw JSON any more.

Two things stay deliberately open, and say so in their own doc comments:
an action's `params` (per-plugin — `branchkit-gen` types those from the
receiving plugin's `action_types`) and `commands.push`'s `action` (the
authored dialect is a superset of the wire shape, so one type would lie
about it).

### Closed shapes stopped hiding as JSON

Every remaining untyped member of the generated surface was audited
against the code that produces it, and either declared or defended in
writing. Newly typed here:

- `hud.push` takes `HudFragment[]`
- `hud.create_channel` takes the `Anchor` enum (an unrecognised value is
  now an error instead of a silent fall back to the default)
- `selection.set` takes `HUDItem[]`
- `keybinds.register` takes `RegistrySnapshot`
- `commands.enumerate` returns a typed `binding`
- `commands.push` takes `CommandSpec[]`
- `on_commands_changed` carries typed command snapshots — and
  `disabled_plugins`, which the schema had been omitting entirely

Untyped members across the three SDKs: 193 → 147. What is left is listed
field by field, each with a written reason, in the generator's fidelity
ledger (every remaining member is opaque by declaration in the Rust source).

### Known gap

A command `pattern` token is `string | string[]`, an untagged union. The
generator refuses to emit one rather than degrade it to raw JSON, so
`CommandSpec.pattern` and `.variants` stay open and the hand-written
command builder remains the way to construct a pattern.

### Also

First tagged release. `bun add github:branchkit/plugin-sdk-ts#v0.2.0`
pins a fixed tree — until now a git-URL install tracked `main`, so a
plugin's build shifted whenever this repo moved.
