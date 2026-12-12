---
name: xxd-panel-406
description: "XXD Panel 406｜Binary Colour Grid: keeps the photograph's true look in the upper half and turns the lower half into a binary character-art pixel-pop illustration on a cool pale grey-white ground. It distils the subject into one solid silhouette rasterised into a full-bleed array of monospaced digits, built with cell-by-cell characters, hard-edged flat colour fills and stepped pixel edges, with no outline. Saturated hues taken from the photo step through analogous light-and-shade blocks against crisp black digits. The subject sits low on the central axis, cropped by the bottom edge and balanced by sparse digit columns dropping from the top, with no added ornament or extra words beyond the image-building digits. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-406 or asks for binary character art, pixel-pop grids or digital-terminal posters from a photo."
---

# XXD Panel 406

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph's true photographic look, while the lower half turns into a binary character-art pixel-pop illustration on a cool pale grey-white ground. Distil the photo's subject, simplify it into one solid silhouette and rasterise it into an array of monospaced digits. Build the form strictly through cell-by-cell character setting, hard-edged flat colour fills inside the cells and stepped pixel edges, drawing no contour outline on the subject: let it emerge solely through black digits gathering from sparse to dense and massed coloured cells. Take the hues directly from the photograph and let them shift with each image, stepping the coloured cells through analogous tones along light and shade, locking saturated, vivid colour blocks onto the high-key pale ground in strong contrast with the black digits to carry a bright, playful feeling. Run the character grid full-bleed; anchor the subject low on the central axis so it is cropped by the bottom edge, counterweighted by sparse columns of digits dropping from the top edge to achieve a sparse-above, dense-below balance. Leave the empty areas free of any added decoration, and render no titles, labels, captions or other lettering beyond the digits that build the image, preserving a geeky, deadpan digital-terminal pop aesthetic. Reject contour outlines around the subject, soft gradients or painterly brushwork, dark or low-saturation grounds, arbitrary colours disconnected from the photo, uncropped floating silhouettes, decorative additions in the whitespace, and any lettering or captions outside the image-building digits.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-406/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-406-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
