# ARME AI CREATOR STUDIO — SUPREMO INFINITE

Governed by **ARME INFINITE — LOCKED ULTIMATE MASTER** for Gupta Industries.

## Latest update — 29 December 2026
- Copy actions retain the Clipboard API and compatibility copy route. If both are blocked, a visible manual-copy panel opens with the complete command in a selectable text area, a **Select all command** control, and desktop/mobile instructions.
- Image and video prompts enforce a **bright product-first contrast rule**. Dark/black/charcoal is not the default. Background tone is chosen to contrast with the actual product material and finish while keeping the product dominant.
- Video narration supports English, Hindi, optional Hinglish, and Random English/Hindi selection.
- Presenter identity can be a fictional AI-generated adult face, a user-uploaded presenter photo (only with permission), or no presenter. Random creative mode can vary presenter layout and language without changing product identity.
- Original product source-image archive and product catalogue records are retained.

## Included files
- `index.html` — responsive Product Identity, SKU, listing, prompt, caption, component and QA workspace.
- `products.json` / `products.js` — catalogue product records.
- `arme_master_rules.json` — taxonomy, SKU, creative governance, contrast, presenter and copy rules.
- `arme_size_dropdown_policy.json` — dependent size options and ARME nominal size conversion.
- `arme_supremo_architecture.json` — logical 15-engine architecture.
- `ARME_PROMPT_SYSTEM_POLICY.json` — prompt system policy.
- `ARME_INFINITE_MASTER_COMMAND_EXACT_900.txt` — exact 900-character global video master command.
- `ARME_ATTRIBUTE_MAPPING_FINAL_PRINT_POSTER.png` — attribute mapping reference.
- `ALL_PRODUCT_IMAGES_SOURCE.zip` — retained original source product images.
- `QA_REPORT.json` — executed checks and release limitations.

## Important limitations
The workspace generates prompts and copy-ready content; it does not itself render final images/videos or create actual AI faces/voices. Lip-sync and word-level captions require the selected external generator/editor and final media QA. A user-uploaded presenter likeness should only be used with permission.

The copy fallback is implemented as a visible selectable text panel. This update passed static/code checks; browser runtime and physical desktop/mobile clipboard behavior could not be rerun here because Chromium navigation was blocked by the execution environment. See `QA_REPORT.json` for exact scope.


## Final Copy Feedback Patch
- Copy success now displays a prominent green confirmation toast with character count and output ID.
- The toast automatically dismisses after approximately 3.2 seconds.
- If both clipboard methods fail, a visible failure toast appears and the complete command is placed in the Manual Copy panel, selected for immediate manual copying.
- Static checks are recorded in QA_REPORT.json. Live browser/device clipboard behavior is not claimed as tested.
