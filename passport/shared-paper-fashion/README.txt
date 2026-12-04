AKHEERAN STUDIO | REUSABLE INTERACTIVE PAPER FASHION COLLECTION

The PNG artwork is neutral ivory, with natural skin and hair colors. The
wedding-guest figures are fictional. The artwork consists of distinct,
isolated cotton-paper-style cutouts on transparent canvases. No specific
invitation, editor, repository or website was changed.

Each folder has a single artwork PNG and a masks folder. ASSET_MANIFEST.json
lists every visible recolorable garment by person in left-to-right order.
A suit shirt mask includes its visible collar and cuffs where applicable.
One garment mask can have disconnected components, such as two trouser legs
or a shirt collar and two cuffs. Clothes hidden behind another item are not
invented. Skin, hair and visible shoes remain part of the untinted base art.

Genuine RGBA throughout. All masks and artwork use the same 2048 × 2048 canvas.
For each mask, read the alpha channel, not the RGB pixels. White RGB is merely
the matte carrier. Transparent pixels mean no recolor; partially transparent
pixels provide edge coverage. Position a mask and its artwork using the same
coordinates and dimensions. Do not crop or object-fit them independently.

For a texture-preserving tint, keep the source alpha unchanged. Compute a
garment weight as mask alpha divided by source alpha where source alpha is
nonzero. In linear sRGB, one method is to multiply the target color by the
source luminance relative to neutral ivory (clipped to the display range);
blend that shaded tint and the original RGB using the garment weight. When
several masks touch, normalize the weights against the source alpha and use
a single weighted sum. Do not apply a global hue filter to the whole image.
This retains paper fibers, relief, highlights and shadows and does not
recolor unmasked regions. For a palette's lightest hues, keep contrast subtle
rather than replacing all highlights with a flat opaque fill.

All assets were export-registered and checked with independently applied
diagnostic garment colors. The five figures in Friends share a canvas;
keep the image at its native proportions when scaling on smaller screens.

All sets align their soles near the same stage baseline. The five Friends
are the width-constrained exception to nominal adult scale: they stay in a
single row with clear gaps. For consistent on-screen height, place Friends
in a wider region and use the visible artwork bounds in the manifest to
match the height, applying the same position and scaling to its masks.
