# Missing Features: Live Object Model vs AbletonOSC

This document tracks Live Object Model (LOM) features that are not yet exposed in AbletonOSC.

## Missing LOM Classes (Not Implemented)

| LOM Class | Description |
|-----------|-------------|
| **Application.View** | Browser mode, view focus/zoom/scroll, hide_view, toggle_browse |
| **Song.View** | draw_mode, follow_song, detail_clip, highlighted_clip_slot, selected_chain, selected_parameter |
| **Track.View** | is_collapsed, device_insert_mode, select_instrument |
| **Clip.View** | grid_is_triplet, grid_quantization, show_envelope, hide_envelope, select_envelope_parameter, show_loop |
| **Device.View** | is_collapsed |
| **TuningSystem** | Custom tuning systems (Live 12+) |
| **GroovePool / Groove** | Groove files and groove parameters |
| **Chain** | Device chains in racks |
| **DrumChain / DrumPad** | Drum rack pads (128 per rack) |
| **RackDevice** | Chains, drum_pads, chain_selector properties |
| **ControlSurface** | Control surface access |
| **DeviceIO** | Device input/output routing |

## Missing Properties/Methods on Implemented Classes

### Application

- `peak_process_usage` (only has `average_process_usage`)
- `current_dialog_message`, `open_dialog_count`
- `press_current_dialog_button()`
- `control_surfaces` child access

### Song

- `master_track` access (via separate handler)
- `return_tracks` access (via separate handler)
- `groove_pool` access
- `tuning_system` access
- `capture_and_insert_scene()` - partial (only `capture_midi`)
- `is_counting_in`
- `swing_amount`
- `exclusive_arm`, `exclusive_solo`
- `select_all_tracks`

### Track

- `is_frozen`
- `is_showing_chains`
- `group_track` (parent group reference)
- `create_audio_clip()` for arrangement
- `duplicate_clip_to_arrangement()`
- Crossfader assignment

### Clip

- `quantize()` method
- `move_playing_pos()`
- `get_notes_extended()` (uses older `get_notes`)
- `deselect_all_notes()`, `select_all_notes()`
- `crop()`
- `signature_numerator`, `signature_denominator` (clip-level time sig)
- Envelope access (`automation_envelope`)

### Device

- `is_active` on/off
- `latency_in_samples`
- `can_have_chains`, `can_have_drum_pads` (partially - query only)
- **No chain/rack navigation** - can't access devices inside racks
- **No drum pad access**

### DeviceParameter

- `default_value`
- `automation_state`
- `state`
- `value_items` (for enums)
- `str_for_value()` - partially implemented as `value_string`
- `re_enable_automation()`

### ClipSlot

- `is_recording`
- `create_audio_clip()`

### Scene

- No methods missing, good coverage

## Summary

The biggest gaps are:

1. **No Rack/Chain support** - Can't navigate into Instrument/Effect Racks, access chains, or control drum pads
2. **No View classes** - Can't control Live's UI views, browser, or visual states
3. **No Groove Pool** - Can't access or modify groove files
4. **No Tuning System** - Live 12's microtuning features
5. **Limited Device nesting** - Only flat device lists, no chain hierarchy
6. **No Clip envelopes/automation** - Can't read or write automation data

The project covers the most commonly needed functionality well, but deeper control over racks, automation, and UI state would require additional handlers.

## References

- [Live Object Model Documentation](https://docs.cycling74.com/max8/vignettes/live_object_model)
- [Full Python Live API Documentation](https://structure-void.com/PythonLiveAPI_documentation/Live11.0.xml)
