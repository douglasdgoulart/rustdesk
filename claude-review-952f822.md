# Review of 952f822 against 621cace: Android soft-keyboard Backspace handler

**Verdict:** All three earlier findings are closed in the handler. I found no new source-level blocker. `android_soft_keyboard_backspace.dart` line numbers below are from the diff (61 lines). The `remote_page.dart` lines come from the context you supplied.

## State machine as written

- Lines 10-12: non-Backspace events are ignored.
- Lines 13-17: Up returns `handled` only if `_handledDown` was set, and always clears it.
- Lines 21-23: a Repeat without `_handledDown` is ignored.
- Lines 24-30 (gate), 31-36 (modifier) and 40-49 (selection/composition): a Repeat with `_handledDown` returns `handled` and does nothing else. A Down in those states clears `_handledDown` and returns `ignored`.
- Lines 53-59: the controller is mutated, `onChanged(next)` is called, `_handledDown = true`, and the result is `handled`.

The invariant is that `_handledDown` is true only after a Down this handler consumed. That Down has already driven `onChanged`. A Repeat or Up is consumed only under that condition. Otherwise it is left to the parent, so the parent sees a whole Down/Repeat/Up sequence or none of it.

## The three earlier fixes

1. **Modifier mismatch: closed.** `remote_page.dart:449-454` ORs the cached `inputModel` state with `HardwareKeyboard`. A Down with a modifier is ignored at lines 31-36 and the parent sends the shortcut. Repeats follow via line 21 and the Up is ignored at line 16. A cached `ctrl`, `alt` or `command` that is stuck true only disables this handler, which falls back to base behavior. It is not a leak.
2. **Ignored Down, handled Repeat, leaked Up: closed.** Lines 21-23 ignore any Repeat that follows an ignored Down, so the Up is also ignored. This is covered by the test "repeat after ignored down".
3. **Controller mutation while the gate is off: closed for this handler.** The gate guard at lines 24-30 comes before every mutation. `handleSoftKeyboardInput` (`remote_page.dart:422`) reads the same `inputModel.keyboardInputAllowed` synchronously. So the controller is never mutated while `onChanged` would be dropped, and the two cannot diverge within one call.

## Event sequences

| Sequence | Result | OK? |
|---|---|---|
| Gate true at Down, false at Repeat | Repeat handled with no mutation, Up handled | Yes, no leak, no mutation |
| Gate true at Down, false, then true again | Edits resume on the next Repeat, and the field stayed in sync during the off phase | Yes |
| Gate false at Down, true at Repeat | Down ignored, Repeat ignored (line 21), Up ignored, parent sees the full sequence | Yes |
| Modifier pressed or released mid-hold after a handled Down | Repeats are swallowed or resumed, Up handled | Yes, no leak. Deletion pauses while the modifier is held. |
| Down ignored for modifier, composing or selection, then the condition clears | Repeat and Up still ignored | Yes, parent sequence stays consistent |
| Composition starts mid-hold after a handled Down | Repeats swallowed (lines 44-46), Up handled | Yes, no leak, deletion stalls |
| Selection reaches 0 mid-hold | Repeat handled with no mutation, Up handled | Yes, see note 2 below |

## Non-blocking notes

1. **Gate off, Down ignored (runtime uncertainty, pre-existing).** The ignored event bubbles to the parent. The framework's text-editing shortcuts above this `Focus` may also run a `DeleteCharacterIntent` on the hidden field. That would mutate the controller while `handleSoftKeyboardInput` drops the change, leaving `_value` stale. This is not provable from the supplied source, and base behaved identically, so it is not a regression. The test name "leaves the hidden field unchanged" is true only for the handler in isolation. Closing it would mean returning `handled` for a gated Down and setting `_handledDown = true`. That changes which path owns Backspace while the gate is off, so decide it deliberately.
2. **Stall at selection 0 mid-hold (design limitation).** After a handled Down, once the filler is consumed the repeats are swallowed and the remote stops receiving deletions. A fresh Down on an empty field does go to the parent and repeats there. This needs more than about 1024 deletions in one hold, unless the field is reset elsewhere. It is not a state leak. If it matters, the fix is to send `VK_BACK` on Repeat at `start == 0` instead of swallowing it.
3. **Stale `_handledDown`.** This can happen if the field unmounts or loses focus mid-hold. It is harmless. The next Down re-evaluates and resets it, and the parent never saw the consumed Down.
4. **`_value` divergence (pre-existing).** If the field changed while the gate was off, `_value` is stale and the length diff at `remote_page.dart:389-395` can misclassify the next edit. The handler does not cause this.
5. **Test gap.** There is no test for a handled Down followed by a Repeat with `inputAllowed: false`, which should return `handled` with the text unchanged and then an Up of `handled`. The same applies to a modifier pressed mid-hold.

## Conclusion

The gate issue is closed at the handler level, as are the modifier and Repeat/Up-leak issues. There are no remaining source-level blockers. Nothing here says how this behaves on a device. Note 1 is the only item that could change the gate-off behavior, and it needs a runtime check.
