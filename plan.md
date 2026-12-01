# Terminal Input Box

Provides a library for managing terminal input inside a box-like area.

Project title:      Terminal Input Box
Repository name:    terminal-input-box
Colloquial name:    `tib`

Do not use word-wrapping in this document; it's unnecessary because the human reads the document in a GUI that applies word-wrapping at render time to match the width of the GUI window.

## Goals

- [x] Customizable key bindings.
    - [x] Allow "overlaying" a set of key bindings.
- [x] Bindable commands.
    - [x] Basic set of bindable commands for input editing.
    - [x] Extensibility framework to allow registering custom bindable commands.
- [ ] History integration through a history provider interface.
    - [ ] Default to no history integration.
    - [ ] A built-in optional simple in-memory history provider can be used.
    - [ ] Or the host can provide its own custom history provider at runtime.
- [x] **(LATER?)** Completion integration through a completion provider interface.  This can be delegated to the host, for now.
    - [x] **(LATER?)** Default to no completion integration.  This can be delegated to the host, for now.
- [x] Input coloring.
    - [x] Optional interface for host to control input coloring.
    - [x] Default to no input coloring.
- Hookable events.
    - Enough hooks that a caller can manage optional contextual regions, such as a clickable toolbar, or a hint row, or etc.
    - [x] **(HOST)** Allow optional contextual regions outside the border.  This can be delegated to the host; the `binding_resolver` enables the host to handle mouse input that the `editor_context` doesn't.
    - [x] **(HOST)** Allow optional contextual regions inside the border?  This can be delegated to the host; the `binding_resolver` enables the host to handle mouse input that the `editor_context` doesn't.
- [x] Optional interface for host to provide input.
    - [x] Default to using built-in input driver for native VT input.
    - [x] Optional interface for the host to provide its own input driver.
    - [x] `term_out_hook` callback for host to handle output.
    - [x] `term_in_hook` callback for host to provide input.
- [x] Region.
    - [x] Let the caller specify a screen region, and whether the region can grow vertically as needed (and min and max heights).
    - [x] Optional border around the input box (imagine line drawing characters, or block graphics like Codex uses, or custom-defined borders).
    - [x] Support for irregular shape on the first line (e.g. prompt on the left and right-prompt on the right).
- Display.
    - [x] Custom border drawing.
    - [x] **(HOST)** Custom prompt drawing.  This can be delegated to the host; providing `set_left_text()` is sufficient for the host to handle the rest of the prompt display.
    - [x] **(HOST)** Custom prompt drawing, optionally within border.  This can be delegated to the host, via `border_definition` customization.
    - [x] Custom padding inside border.
    - [x] Relative cursor positioning, esp. for multi-line display.
- [x] Platform abstraction.
    - [x] Abstract platform-dependent functionality behind an interface, and only provide a built-in lowest-common-denominator implementation.
- Config options.
    - [x] Word wrapping.
    - [x] Multi-line.
    - [x] Horizontal scrolling.
    - [x] Vertical scrolling.
    - [x] Max width.
    - [x] Max height.
    - [x] Variable height (grow up to max height).
- [x] Max input size.
- [ ] Bracketed paste:  ON: `\x1b[?2004h`, OFF: `\x1b[?2004l`, BEGIN: `\x1b[200~`, END: `\x1b[201~`.

## The Host Must Always Control The Input Loop

Readline likes to go into modal dispatch loops.  That design choice creates problems for some hosts.  When tib wants a modal dispatch loop, it needs to find a stateful way to achieve the desired functional behaviors without actually using a modal dispatch loop.

`digit_argument` and `editor_context::apply_argument_bindings` show how to accomplish the effect of a modal dispatch loop without actually using a modal dispatch loop.

## Binding stack

Each noncopyable `dispatcher_target` is owned by a `shared_ptr`.  Each registration supplies one explicit `key_table_list` and one `binding_policy`.  `add_bindings(tables, policy)` retains the supplied list as-is; `add_bindings(table, policy)` wraps a single non-null table in a new list.  The supplier owns the list's contents and may add, remove, reorder, or replace tables without changing the registration or its policy.  Later tables within a list have priority for equal-length matches, and all tables within the list participate in longest-match resolution.  An empty list is allowed and retains its policy boundary.

Both overloads return a value-type `binding_handle` which the caller may discard without removing the bindings.  `handle.remove()` explicitly removes that registration without reordering the others and is harmless if already expired.  Registering the same table or list twice creates distinct registrations.  A handle is only a weak reference; it does not own the target or tables.  Default-constructed, moved-from, and removed handles evaluate to false; copies identify the same registration and observe removal through any copy.  `get_bindings()` exposes const group records for inspection.  Vector mutations can invalidate references and iterators to those records, while copied handles remain usable.

Each group's policy describes its relationship to lower registrations:

- `binding_policy::overlay` searches the list together with lower groups.  Longest-match resolution spans those groups, with later-group priority for equal-length matches, until a fallback or exclusive policy determines whether to continue.
- `binding_policy::fallback` searches below only after a miss.  A viable prefix or complete binding prevents fallback.  On a miss the accumulated sequence is retried against the next group.
- `binding_policy::exclusive` never searches below, even on a miss.  This only excludes lower registrations on that target; it does not exclude other dispatcher targets.

The policy belongs to the registered list, so removing its first table does not remove a boundary or change which registration receives a fallback notification.  A boundary with no lower groups has nowhere to fall back.  Fallback does not remove registrations automatically.  Each crossed boundary is remembered by its handle while the input sequence is pending, and `on_binding_fallback(handle)` is called in search order when dispatch commits the result, including a final miss.  Probing never invokes callbacks.  Pending notifications retain neither targets nor lists.  Removed registrations are skipped, including removal by an earlier callback.  Re-registering the same list creates a new identity and cannot revive a notification for a removed registration.  Discarding a handle preserves notification; removing its registration cancels it.  An owner can end its mode by calling `handle.remove()`, or leave it active to keep allowing fallthrough.  `editor_context` handles its numeric-argument group itself and forwards host groups to `editor_callbacks::on_binding_fallback(ctx, handle)`.

Numeric-argument bindings use a fallback group; switching argument tables removes the old registration and adds the appropriate table through the public API.  Numeric argument mode does not support pushing other modes above it and then switching its tables beneath them.  Parameter requests must supply a nonempty vector of non-null shared key tables so the caller cannot forget to provide bindings to accept the parameter.  The editor builds one exclusive list containing the built-in parameter-editing table followed by the request's tables in vector order; later tables have priority.  The vector supplies additional tables rather than a separately registered group.  Hosts can append sub-mode groups with any policy while a request is active.  Ending the request removes its contextual registration and cancels registered child modes.  Plain binding groups remain active regardless of when they were added, and their suppliers are responsible for removing them.  Outstanding copies of the request group's binding and mode handles become expired.

To supply a group of overlaid tables, put them in one `key_table_list` and register the list with the desired policy.  Use the single-table overload when only one table is needed.  To supersede outer bindings, register the new list or table using `exclusive`.

### Input patterns and insertion

Self insert and quoted input use ordinary pattern bindings and resolve as `dispatch_outcome::match`. `%s` matches one complete self-insertable UTF8 codepoint, including the existing modified-NUL encoding; an incomplete codepoint remains pending, and malformed UTF8 does not match. `%b` matches any one byte, including NUL and invalid UTF8 bytes. Each operator must be the entire pattern, and neither adds parameters. Consumers use `resolved_binding::sequence` and its explicit length, including for NUL. The legacy `key` field is the final matched byte; `sequence` contains the complete character.

Patterns that combine `%s` or `%b` with anything else are invalid, including repeated operators, literal prefixes/suffixes, other operators, and binary suffixes. `key_table::add` rejects these patterns before modifying the table. The matcher retains a defensive position/length check inside the `%s`/`%b` cases and returns their complete, prefix, or miss result directly; it does not pre-scan patterns on each input step. Escaped forms such as `%%s` and `%%b` remain literal text. Non-pattern bindings are unchanged. Existing `%#` and `%!` parameter captures retain their semantics.

`make_default_key_table()` explicitly binds `%s` to `self-insert`. Empty tables do not enable or prohibit insertion implicitly. To read a character, register an exclusive mode with `%s` bound to a contextual capture command and optional literal cancellation bindings. The command copies `sequence`, completes its mode through its handle, and resumes the original operation with that character. Completing before resuming permits the operation to install another mode safely. `self-insert` inserts the matched input unit when supplied, otherwise the legacy key byte; it never interprets arbitrary pattern parameters as insertion text. Batching only combines subsequent input-unit matches for the same insertion command and target without crossing deferred fallback notifications.

Longest matches win. At equal lengths, normal target/group/table priority applies, and literals precede patterns within one table. A higher table's `%s` can therefore override an equal-length literal in a lower table. Longer viable bindings still delay dispatch until completion, mismatch, or ambiguity resolution. `resolved_binding::is_input_unit()` identifies standalone `%s` and `%b` patterns independently of their command targets. Recognition probes accept a full binding or prefix, or a run of these input-unit patterns; probes neither dispatch commands nor consume modes.

`quoted-insert` saves its numeric argument in a new contextual mode and installs an exclusive table binding `%b` to the private contextual `quoted-insert-byte` command. That command is absent from the global registry and unavailable after the mode ends. Positive counts repeat the next byte, negative counts quote the next N bytes once each, and zero consumes the next byte without insertion. NUL is consumed without insertion. This command does no read-ahead and preserves quoted insertion's overwrite, undo, and last-command behavior. Nested invocations retain separate counts; completing or cancelling the innermost quote restores the outer operation. The editor holds the current quote handle, and each quote frame remembers its previous handle. Cleanup restores that previous handle only if the ending frame still matches the held handle and the previous registration remains active. The private byte command uses its selected contextual registration's state directly. A quote can run inside a parameter request, and a parameter request can temporarily suspend an outer quote. Ending the request cancels registered children before restoring its saved editor state.

The former `key_table` self-insert constructor argument and accessors, insertion-specific dispatch outcomes and binding targets, resolver quote-pending query, and special quote-request return value have been removed. Callers construct ordinary tables, add explicit patterns, and inspect command targets and matched sequences. Direct dispatch of an absent binding no longer synthesizes self insert.

### Contextual mode registrations

`editor_context::add_mode(const char* name, contextual_mode)` registers optional binding tables, a copied command table, shared opaque state, and an `on_end(editor_context&, bool canceled)` callback together. Command names must outlive the registration. A mode without binding tables can provide contextual commands alone; it receives an empty overlay binding registration for its identity and lifetime. Registrations nest in order; a newly registered mode is a child of the current innermost mode. The name parameter must be non-null and nonempty in every build. In `#ifdef DEBUG` builds it is copied into the `m_debug_name` registration field for debugger inspection; Release builds do not store it. Duplicate names are allowed. Registration identity and runtime behavior use held `binding_handle` values, with no name lookup or type-marker mechanism.

The returned `binding_handle` is the mode's binding registration, with no separate mode identity, counter, or editor-context ownership pointer. It is weak and explicitly managed: discarding it does not unregister the mode. `editor_context::end_mode(handle, false)` ends the mode successfully; `handle.remove()` cancels it. Both cancel children in innermost-first order. Handles and bindings for the entire ending subtree are detached before callbacks run. Cleanup is invoked once; repeated and reentrant requests are harmless. Requests to end a still-active ancestor during child cleanup are deferred until the current restoration finishes. Child cleanup cannot install a replacement beneath an ending parent. The final callback of an ordinary completion or explicit cancellation may start the next operation after restoring its state. The existing binding-removal notification connects that registration to editor-owned cleanup. Contextual commands, state, nesting, and cleanup remain in `editor_context`; `dispatcher_target` only manages ordinary binding groups.

Command lookup searches active contextual tables from innermost to outermost, then the global registry. Binding-policy boundaries do not mask outer contextual commands. `get_dispatch_mode()` identifies the selected command's registration, and `get_dispatch_mode_state()` retains its opaque state through the call, including nested dispatch and removal of its registration. Hosts cast the state to their mode-specific type. Dispatch restores the outer selected command state when a nested call returns.

`cancel_modes()` cancels all registered transient modes while preserving plain `add_bindings()` registrations. Global cancellation rejects new mode registrations until teardown finishes. Editor reset, initialization, completion, and text transfer use this common path instead of naming individual modes. A reset also prevents its dispatch-notification callback from installing replacement modes. Resolver reset and target-list changes do not cancel target-owned modes. Lookup sees their active tables. Other dispatcher targets retain ordinary resolution priority; an exclusive registration excludes only lower binding groups on its own target.

Parameter requests use the common registration and command-lookup machinery, while retaining specialized handling of their buffer, presentation, numeric argument, and editing/undo state. Their `on_end` callback runs after state restoration and can start another request after ordinary completion. Arbitrary nested full parameter requests remain unsupported; quoted-input and external registered modes can nest inside a request.

### Input-stream recorder ownership

Each `binding_resolver` directly owns one initially empty `macro_recorder`; recording buffers allocate when needed. Resolved results hold weak recorder references, and command functions access the producing stream through `resolved_binding`. Destroying or replacing the resolver detaches its recorder, so retaining the recorder cannot revive old resolved results. Moving a resolver transfers ownership and keeps its results valid; move assignment invalidates results from the replaced stream. Probes share binding registrations but own independent recorders. Recorder ownership is independent of editor focus and also supports non-editor dispatcher targets. There is no `binding_resolver_state` wrapper.

## Internal encoding

- Use UTF8 internally.
- Clink and List-Redux ultimately want a limit expressed in WCHAR, but that conflicts with using UTF8 internally.
  - `wchar_t` in gcc/Linux is UTF32, but `wchar_t` in MSVC is UTF16.
  - Is it worth being templated so the host can choose `char` (UTF8) or Windows `wchar_t` (UTF16), or just always use UTF8 and leave any UTF16 support to be post-processing by the caller?  _[NO:  I don't want to maintain multiple access models or underlying algorithms; UTF8 is more compact and there is little enough encoding translation required that if a host really needs UTF16 then they can perform additional translations.]_

## Data Structures

- Use a flat sorted line of key binding sequence strings.  I'm not a fan of using a trie for managing key bindings.  The performance benefits are negligible and require complex traversal implementations to successfully use the trie.  _[YES:  perf testing shows a trie is massive overkill.]_
  - _[Also, this was crucial for supporting mouse input bindings.]_
- Each tib has a separate class instance associated with it.  The host can choose which tib is active, and will call appropriate input and dispatch functions to provide an input loop.  Or optionally call a generic encapsulated input loop implementation.
- Minimal "repaints" are important.  Maintain a cache of what's been displayed, and when updating the display skip displaying any line that's the same as what's already displayed.  And a minimal sub-line to display, by clipping leading/trailing graphemes that match what's already displayed.  IMPORTANT:  Clip based on grapheme boundaries, NOT on byte or character or encoding boundaries!

# NOTES

- The flat list of key bindings is already a problem.  I overlooked the fact that it doesn't always have the full sequence to match at first.  So, that forces the design back to a trie.  But I still want a flat list as the central source of truth -- the trie can be re-generated on demand after changes to the key table.  _[NO:  overlay tables complicate the tries anyway, and empirical testing on an Alienware m16 R2 Intel Core Ultra 9 185H 2.30 GHz resolves 26,000 key sequences in ~165ms **without** a trie, so a trie is overkill.]_

- I'm considering starting from the List-Redux el cheapo input routine as a starting point, and refactor that into a class with an input driver and so on.  _[That's what I did.]_
