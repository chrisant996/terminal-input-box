# Issues

# TO DO

- [x] The threading assertions need to relax when exiting in response to the CLOSE event during the CtrlHandler thread.
- [x] Need a way to tell `display_manager` about faces that include hyperlinks:
  - [x] The display optimizations must not split a run of a face that includes a hyperlink.
  - [x] A hyperlink needs to be terminated when a run of the face ends.
- [x] Support DECSET 2026 Synchronize Output.
- [ ] Needs a way to indicate whether a given `editor_context` is active, so that inactive ones do not set the cursor position.
- [ ] `editor_command_func_t` passes an `editor_context&`, but that makes it difficult for subclasses to store instance-specific data.  How can commands gain strongly-typed access to the subclass for a given `editor_context` instance?  This is a long-standing clumsy design detail for which that I'd like to find a cleaner alternative, if possible.  But I don't want to make `editor_context` use the Curiously Recurring Template Pattern, for example.

## Open Questions

- Should tib display the message on the first _displayed_ row?  But that's going to have weird side effects, and probably should go on a FUTURE list.  Or it could optionally go in an `additional_display_line`, but currently that interface doesn't have a way to merge an internal list with an external list.
- Should a suggestion cause a single line input box to scroll horizontally to ensure the suggestion is visible?  How far should it scroll?
- CLINK: the numeric argument message in Clink is only drawn on the first row, so if the display is scrolled then the message is not visible.  And if the whole line is reverted, then the place where the message would have been displayed does not get redrawn properly.

## Sufficiency

- [x] Does tib need built-in support for Clink's `override_match_line_state` facility?  _[No, that's solely part of the completion system, which is entirely external from tib.]_
- [ ] Clink needs to be able to integrate its auto-suggestions and suggestion list with `editor_context`.
    - [x] Needs built-in support for the `Right` / `F2` hint, and other similar inline hints.
    - [x] How to render auto-suggestion?  Clink replaces the `rl_line_buffer` global, but tib doesn't allow that.
    - [ ] Hooks so Clink can exert appropriate influence.
    - [ ] Expose enough internal states for a caller to manipulate its other features based on `editor_context` state; e.g. to suppress an external suggestion list while certain `editor_context` modal states are active, such as incremental history search or execute-command or etc.
    - [ ] `del-line` and/or `clink-reset-line` needs to be able to clear suggestions.
- [ ] `del-line` and/or `clink-reset-line` needs to integrate with history provider support.
- [x] Readline supports "shadowing", where `a` can be bound to one thing, `abc` can be bound to another thing, and typing `abx` dispatches the `a` binding with `bx` still in the input queue.
- [ ] Does tib need to include a VI mode?  _[Yes.]_
- [x] Make sure a host (e.g. example.exe) can provide a command/mode to read a command name and invoke it. _[The host can erase the current tib and do whatever they want (including start a new tib) to select a command, and then show the original tib again and run the command (or even run the command and then show the tib).]_
- [x] Enough built-in capabilities for a host to support recording keyboard macros. _[The `dispatcher_target::dispatch` callback has everything that the host needs -- the host can track the recording state, and `dispatch` receives the key sequence.  That doesn't get confused when replaying macros because a key sequence that invokes a macro is not dispatched; only the macro content gets dispatched.]_
- [x] Make sure the host has enough influence to easily allow some hooks:
    - _before dispatch_ (can probably be handled by `dispatcher_target::dispatch` callback)
    - _after dispatch_ (can probably be handled by `dispatcher_target::dispatch` callback)
    - _on input line changed_ (can probably be handled by `dispatcher_target::dispatch` callback)

## History Provider

- How to integrate with a history provider?  Or is that something that can be delegated to the host?
- Maybe provide a simple in-memory history list, but without history searching or filtering or etc (delegate that to the host).

# Work In Progress
