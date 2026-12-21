# SpriteCook character workflows

## Choose a workflow

Call `list_character_workflows` before planning a cast. Include `project_id` only for a project the user selected. Check `generation` for current options and credit estimates. Check `character_preset` for project defaults. A null preset means the project has no saved character settings.

1. Honor explicit choices, including the model. For an existing cast or automation, keep the established workflow unless the user wants to switch. Reuse an existing still directly when only animation is needed.
2. With a saved project preset, pass the same `project_id` to `generate_character`. Omit inherited fields. An explicit argument overrides that setting for one character. The result belongs to that project.
3. For a new cast without a preset or other preference, explicitly pass `workflow="guided"` if the catalog and tool schema support it. The server falls back to Classic when both workflow and preset are absent. Choosing Nano Banana 3 alone does not enable Guided.
4. On an older connection, use only fields advertised by the tool. If the user needs Guided controls that are missing, explain the limitation before spending credits. Never silently substitute Classic for a requested Guided result.

## `generate_character`

Supply a `prompt` describing the subject, silhouette, clothing and palette. Supply `perspective` unless inherited. A character's visible height and its transparent canvas dimensions can differ.

- Guided uses Nano Banana 3 (`gemini-nano-banana-3`). Omit `model` to let the workflow select it. `target_height` is an approximate sprite height of 32, 48 (default) or 64 pixels. Inspect the result on its native grid before sizing other assets.
- Choose `platformer` for side views, `topdown` for an overhead game, or `isometric` for a fixed 2:1 view. Only Guided topdown accepts `camera_angle`. Use 32 degrees for more face or 45 for more overhead. Omit the angle for platformer and isometric.
- Classic defaults to Nano Banana 2.1. Omit `target_height` and `camera_angle`. Use `list_generation_models` to check availability and costs for an explicit model. If the requested model conflicts with the workflow, clarify the choice before generating.
- Both workflows accept `art_style`. Choose from `generation.art_styles` (currently `auto`, `hi-bit`, `chibi`, `chunky`, `retro`). Use `auto` to drop a saved style for one call.

Example arguments for a new top-down character

```json
{
  "prompt": "Marsh courier in a yellow raincoat, dark boots and a green satchel",
  "workflow": "guided",
  "perspective": "topdown",
  "target_height": 48,
  "camera_angle": 45,
  "art_style": "chunky"
}
```

With a saved preset, a matching second character needs just `project_id` and a new `prompt`. For one Classic character without the saved look, add `workflow="classic"` and `art_style="auto"`. Neither call changes the preset.

Check `character_settings` when returned. Use `wait_seconds` (0-90) or poll `check_job_status` as directed. Use the finished `assets[0].asset_id` as `character_id`. Keep the resolved perspective for animation. Check the first character before generating the rest of a cast.

## `set_character_preset`

Only save, replace or clear defaults when explicitly asked. Read the selected project's preset first. Send `project_id` and a complete `preset` with `workflow`, `perspective` and any compatible style, model and guide settings to keep. This replaces the whole preset. Leave out the prompt and job options. To clear, pass only `project_id` and `clear=true`. These changes cost no credits and affect future characters. Existing assets and queued jobs stay unchanged.

## `generate_character_animations`

Generate preset and/or custom animations for a base character asset. Returns a character-animation run immediately by default; follow the returned polling contract until canonical `assets` entries are ready.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `character_id` | string (required) | - | Base character asset id: a `generate_character` result or any owned character still, including an edited, uploaded, or sliced sprite |
| `perspective` | string (required) | - | Same perspective used for the base character |
| `animation_ids` | string[] | perspective defaults | Preset ids from `list_character_workflows` |
| `custom_animations` | object[] | null | Custom animations with `{ id, label, prompt, source_view, output_frames }` |
| `bg_removal_provider` | string | "basic" | `basic` or `photoroom` |
| `wait_seconds` | int | 0 | Optional bounded wait from 0-90 seconds before returning the polling contract |

Choose animation IDs and custom source views from the current catalog for this perspective. Check available directions and prep costs before promising a full set.

Character animation runs use `pixel-engine-v1.1`; this tool has no `model` argument. For `pixel-engine-v1.5`, animate each motion separately with `animate_game_art` on the same still (see `spritecook-animate-assets`). Run outputs use their own canvas, which is usually larger than the base still and not aligned to it; match frame 0 against the still locally when the hand-off must not jump. Fast jumps and overhead swings can touch the canvas edge, so check those frames. Two identical calls sent together can return the same run; send one call per take you want.

Passing any owned still as `character_id` is often the best way to animate a character that matches an existing art style. Give uploaded or sliced assets a descriptive label first with `update_asset_label`, because the label can feed the automatic animation prompt.

Custom animations use the custom prompt as the final animation prompt and skip preset prompt enhancement. `source_view` defaults to `front_idle`; if another source view needs prep, SpriteCook uses the matching workflow prep dependency for that perspective. A `source_view` selects a supported workflow input, not an arbitrary new state such as curled-up sleep. For a custom state that needs a different starting pose, prepare the still with `generate_game_art` first, then use `animate_game_art` on that prepared asset.

Example custom animation:

```json
{
  "label": "Spin Attack",
  "prompt": "Spin in place with a quick sword slash, looping cleanly.",
  "source_view": "right_walk",
  "output_frames": 8
}
```

## `check_character_animation_run`

Check a character animation run by id. Returns run status, item statuses, canonical generated `assets`, prep state, failures, and credits.

## New skin: `reskin_character`

Gives an animated pixel character a new look without animating it again. SpriteCook repaints the first frame of each facing's idle and rebuilds every frame of every animation from it, so the moves, frame counts and timing stay the same. Only offered when the server has New skin on; if the tool is missing, it is not available yet.

Use it for enemy variants (a frost boar, a golden boar), team or faction colours, outfits and armour on the same body, materials (stone, gold, ice), and day or season versions. It works best on recolours, materials and clothes that keep the outline. It cannot change the shape: wings, a tail, a bigger weapon or a different body need a new character from `generate_character` instead.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `character_id` | string (required) | - | Base character asset id that already has animations |
| `description` | string | null | The new look, up to 300 characters, for example "a frost boar with icy blue fur and white tusks" |
| `animate_rest` | bool | true | Also animate the ones that stay out again from the new character, at the normal animation price |
| `confirm` | bool | false | `false` runs only the free check; `true` with a description starts the paid paints |
| `wait_seconds` | int | 0 | Optional bounded wait from 0-90 seconds |

Workflow:

1. Call `reskin_character(character_id)` without `confirm`. The free check returns `status="planning"`; poll `check_character_skin(skin_id)` until it is `planned` (seconds to a minute).
2. Show the user what the check found: `new_look` (follow the repaint directly), `new_look_with_key_frames` (frames that move too far, such as a jump's airborne frames, follow extra key frames painted on one sheet per facing), and `stay_out` with the reason. With `animate_rest=true` the ones that stay out are animated again from the new character; `price.animate_rest_credits` is that extra cost. Show `price.credits` (one paint per facing plus one per key frame sheet). Paints that fail the outline check are refunded and painted once more.
3. Only after the user agrees, call `reskin_character(character_id, description=..., animate_rest=..., confirm=true)`.
4. Poll `check_character_skin(skin_id)` until `ready` or `failed`. Ready returns `new_character_id`, the new character in `character`, and the new animations in `assets` with `sprite_url` and `spritesheet_url`. When `animate_rest` was asked, `animate_rest.poll` points at `check_character_animation_run` for those animations. A failure carries a short `error`, and its credits are refunded.

Write the description as the whole new look, not a change list ("a knight in red and gold armour", not "make the armour red"). Do not ask for new parts sticking out.

## `check_character_skin`

Check a skin from `reskin_character` or `reskin_animation`: `status` (`planning`, `planned`, `painting`, `applying`, `ready`, `failed`), progress per paint in `paints`, results when ready, `credits_used` and `refunded_credits`.
