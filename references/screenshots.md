# Store screenshots

Follow the [editor workflow](editor.md) for catalog choices, scoped changes and focused previews. For revisions inspect the JPEG returned by `edit_design`. For saved sets use `preview_screenshot_set`. Resume with `get_screenshot_preview` using only `projectId` and `previewId`. Use `preview_layout` with a full unsaved `layout` or a saved `variantId` for client-side previews.

Use `model3D` for new devices and frame changes. Choose a catalog model and finish, with all three rotations set to zero for a straight-on view. Phones can also use a calibrated `handheld-<id>` pose. Use `variant3D: "none"` for frameless UI. Keep existing Classic 2D frames on unrelated edits. Never add one by clearing `model3D`, using `flat`, or supplying a device ID alone.

## Build a story from the actual app

1. Confirm the store, device families, locales, and target audience. Compare how
   the first few images read at the size seen in search and on the product page.
2. Pick one visible benefit per screen. Lead with the clearest payoff, show the
   action that produces it, then use distinct features or results to support the
   story. For a budgeting app, a sequence could show a spending breakdown, a
   budget adjustment, and the resulting progress. Use features that exist.
3. Put short, concrete headlines next to the UI that proves them. Keep treatments
   consistent across the set. Use device frames where they help orientation and
   verify that important UI remains readable at thumbnail size. Use the correct
   device family's captures for each store and placement.
4. Start with the primary locale. Localize captions and capture localized app UI
   where it affects understanding. Inspect text expansion, right-to-left
   direction, line breaks, currency, and the match between translated copy and
   visible controls. Report missing locale captures explicitly.
5. Check the required dimensions, file types, and count per target before final
   export. Apple's screenshots should show the app in use and can include
   explanatory overlays. For Google Play, use Android captures that reflect the
   experience on each target device. [Apple screenshot guidance](https://developer.apple.com/help/app-review/guideline-reference/2-3-3-screenshots/),
   [App Store Connect specs](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/),
   [Google Play preview asset specs](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en).

## Produce in AppLaunchFlow

Use `list_projects` and `get_project`, checking former names. For a clearly identified new app with no match, call `create_project` once and verify the returned ID. Clarify ambiguous matches. Recheck after uncertain writes.

Every new screenshot set, including broad, custom and original designs, starts from a personalized AppLaunchFlow template. Reuse the confirmed variant and exact saved language. Use `list_variants` only to resolve missing or ambiguous selections. Open once with `open_design`. For alternatives use `edit_design` with `fork:true` and the first batch of changes. Save the chosen fork with `save_design` as a copy. Only if fork saving is unavailable, use `duplicate_variant` once before editing an alternative. Preserve the original unless replacement was requested.

For grouped motion use `group_nodes` then `transform_group`. Center linked crops horizontally. Use `sourceOffset` or `move_by` with `keepLinked:true` for deliberate offsets. In edit_design use `add_illustration` for art and `update_node` for replacements, fadeBottom (%) or any model3D rotation (radians). Screenshot saves default to a copy. Use `saveAsCopy:false` only for an explicit replacement.

Continue each turn from the latest sessionId and revision. Batch changes in one `edit_design` and inspect its JPEG. For ambiguous text use the returned nodeId choices. Avoid reopening, fetching full layouts or rendering again after a successful edit. Use `preview_design` for comparisons or final review, with allScreens:true for full coverage when supported. Check wider overflow before delivery. If pending, reuse the previewId with `get_screenshot_preview` once and stop if still pending. If the widget is hidden inspect the returned JPEG or use `preview_layout` with browserPreview:true when available.

For new work verify 3–10 unique paths in story order via `list_source_screenshots`. Pass the brief as `creativeBrief` to `prepare_screenshot_styles` once, then immediately call `browse_templates` with generationId, catalogKey and deviceType. Show the picker or exact galleryUrl. Reuse the catalog. Wait for a choice unless delegated. Picker confirmation creates the populated variant. Recover a missing result with `list_variants` and catalogKey. Never apply twice. For a chat choice or delegated selection, preview the exact cached style and use `apply_screenshot_style` once when creation is authorized. Preview-only requests stop before saving. If blocked, explain the missing step. Never substitute raw composition or an empty variant.

Customize the selected variant with `open_design` and scoped edits. Before using a new font check `list_fonts` with projectId, upload missing supplied font files via `upload_asset` and verify before rendering. Inspect the JPEG before delivery.

After selection, apply [custom art direction](custom-screenshots.md) as requested. Verify source order after generation.

- **Legacy editing only when sessions are unavailable.** Read `get_editing_reference` for `screenshots` and `get_layout` for the
  exact variant and language. Use `browse_editor_catalog` and `preview_editor_catalog`
  to browse and visually inspect available 3D device angles/finishes, 100 calibrated
  handheld poses (200 with `-mirrored`), Widescreen TV, 182 vector design elements
  (`annotationId`), 31 curated illustration elements (`curatedElementId`), 9 social
  proof presentations, standalone flat UI spotlights, and artwork effects before
  choosing IDs. Use `transform_layout` with its fresh read receipt for scoped changes.
  Use `save_layout` when the edit requires full layouts and preserve the other device
  families and per-size overrides. Resolve the actual screen and node IDs before
  editing. User screen numbers usually start at 1.
- **Localize.** Check `list_translations` and pass the chosen `variantId` to
  `translate_layouts` for new locales. Use a scoped edit for a correction to
  existing translated copy. Retranslation can replace format-specific edits.
  For localized app UI, use `apply_locale_screenshots` on the intended
  variant, languages, device, and platform. Match each translated frame to
  the corresponding app screen, then preview using those per-language paths
  or the matching locale folders. If the live schema exposes
  `frameAssignments`, pass its previewed variant, language, layout hash, and
  exact frame map for each locale. Use `null` for a frame that should keep its image. Preview again if the
  layout changes. Use a scoped frame edit or the dashboard when the guarded
  apply flow is unavailable.
- **Review and deliver.** Inspect the JPEG from `edit_design` or `preview_screenshot_set`. For a private browser preview use `preview_layout` with `browserPreview:true` and open
  the private link once in a browser. If both paths fail, share the editor link and disclose the missing visual check. For final files, check `get_plan_usage`.
  If API access or allowance is insufficient, link the requested variant and
  direct the user to **Export** in the dashboard. Otherwise check
  `list_export_formats`, request `render_screenshots` with explicit
  formats and languages, and poll `get_release_render` to completion. Deliver
  the completed artifact and check its format, dimensions, and screen order.
