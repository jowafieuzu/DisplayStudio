# Display Studio

Display Studio is a small Android tool for people who work with app icons. It does two things:

1. Lets you switch the app's own launcher icon between three different icon types, so you can see how your real launcher treats each one.
2. Includes a **Studio** that turns any image into a ready-to-use icon pack, a vector, or a cleaned-up PNG.

No storage permission is needed: files are picked and saved through the system file picker.

---

## 1. Launcher icon switcher

The main screen shows the app's icon in three forms. Tap one and the launcher icon changes to it. Only one icon is visible on the launcher at a time.

| Icon | What it is |
|------|------------|
| **Raster** | A transparent WebP placed in `mipmap`, with no adaptive wrapper. This is the classic "legacy" icon. |
| **Adaptive** | An adaptive icon: one XML plus one PNG foreground with a solid background. |
| **Vector** | A single vector XML in `drawable`, with no adaptive declaration. |

Use it to compare how a launcher (for example Samsung One UI) masks, scales and frames each type on a real device. The launcher may take a few seconds to refresh after you switch.

---

## 2. Studio

Studio starts from one image (PNG, WebP or JPG) and gives you three kinds of output.

### Prepare the image

- **Remove the white background** around the image (optional), then **trim** every transparent or empty border so the artwork fills its frame as much as possible.
- If the result is not square, **crop it with a draggable square frame** (with a size slider), or **keep it whole and pad it to a square** with transparency.

### Choose how it looks

- **Background color:** Auto (picks a contrasting color from the image's main color), White, Transparent, Sepia, Gray, Violet, Match image edge, or any custom `#RRGGBB`.
- **Image size inside the icon:** 60 to 76 dp on the 108 dp adaptive canvas (70 dp by default).
- **Live preview** through three launcher masks: circle, rounded square and squircle.
- **Pin a test shortcut** to your home screen, to see exactly how your launcher draws the icon.

### Export

**Icon pack (PNG).** A ZIP with a `res/` folder you can drop straight into a project:

- Full set: foreground PNGs for every density (mdpi to xxxhdpi), an optional monochrome layer for themed icons, the adaptive icon XML and a separate background-color file.
- Single PNG: only two resources, `name.png` in `drawable-nodpi` and `asw_name.xml` (adaptive icon) in `drawable-anydpi`. This is handy when you embed the icon into an existing APK by hand. The ZIP includes a short README with the steps.

**Simple vector.** Traces the image into a lightweight vector XML that works on every screen density:

- *Multi-color* (2 to 16 colors, 12 by default), *2 tones*, or *single color* with a color you choose.
- Preview the traced result before exporting. The ZIP contains the vector foreground, an optional monochrome layer and the adaptive icon XML.
- Best for flat artwork with few gradients.

**Trimmed PNG.** Saves one plain PNG, not a ZIP:

- Trimmed to the artwork, background kept transparent.
- Resolution slider from 200 to 1024 px, starting at the image's original size.
- Adjustable margin around the image (0 to 20%, 5% by default) and an optional white background.
- You choose the file name.

---

## Notes

- Requires Android 13 or newer.
- The interface follows the system language: English only.
- The app uses a single light theme.
