# Image Asset Management

This directory stores image files used by the PowerToys User Guide. Preserve source filenames and original formats whenever practical.

## Folder structure

Organize assets by guide chapter:

```text
assets/images/
├── chapter-01/
├── chapter-02/
├── chapter-03/
├── chapter-04/
└── ...
```

Create a chapter folder when the first image for that chapter is added. Git does not track empty folders.

## File naming

**Preserve the original filename supplied by Microsoft or the original source.** Do not rename official screenshots or GIFs to add figure numbers. Avoid recompressing or converting source files.

If two assets have the same filename, keep them in their respective chapter folders. Only resolve a same-folder collision when necessary, and document the reason.

## Local screenshot standard (v1.0)

This standard applies to **screenshots captured by the project/user**. It does not override the source-file preservation and licensing requirements for Microsoft Official or other third-party assets.

| Property | Recommended standard |
|---|---|
| Master screenshot width | **1920 px** |
| Minimum width | **1440 px**, where the UI remains readable |
| High-resolution capture | Up to **2560 px** wide when useful |
| Aspect ratio | Preserve the original; do not stretch |
| Color mode | RGB |
| Static screenshot format | PNG |
| Animated demonstration | GIF |
| Original diagram/vector | SVG; use PNG when SVG is unsuitable |
| Resolution metadata | PPI is secondary; pixel dimensions and legibility matter most |

### Capture and preparation guidance

- Capture the application at a resolution where labels, menus, and controls are clearly readable. Prefer a native-resolution screenshot rather than enlarging a small capture.
- Use 1920 px width as the preferred target for full-screen or suitably wide captures. If the original capture is narrower, do not upscale it merely to meet the target.
- For application-window or dialog screenshots, preserve the window's natural dimensions and aspect ratio. Do not force every image into 1920 × 1080.
- Keep the complete UI context needed to understand the instruction. Crop only project-owned screenshots when removing irrelevant desktop space improves clarity; never crop a Microsoft Official screenshot.
- Do not add annotations, arrows, or labels to the archival master. If an instructional annotated version is needed, save it as a separate project-created derivative and retain the unmodified original.
- Check readability at the intended Markdown and PDF page size before accepting the image.
- Avoid unnecessary recompression. Keep the clearest practical PNG/GIF/SVG source.

## Markdown embedding

Use paths relative to the Markdown chapter file. For example, from a chapter file under `chapters/02-window-management/`:

```markdown
![FancyZones Settings](../../assets/images/chapter-02/settings.png)

**Figure 2.1-1 – FancyZones Settings. Source: Microsoft Learn.**
```

Animated GIFs can remain animated in GitHub's Markdown view. PDF export generally represents an animation as a static frame.

## Microsoft Official screenshots and images

Microsoft's published copyright guidance permits use of qualifying Microsoft product screenshots in documentation, educational brochures, tutorial books, videos, and websites, subject to its conditions. Before adding an asset, check the current guidance and confirm that the specific image is Microsoft-owned rather than third-party content.

Key conditions in Microsoft's screenshot guidance include:

- Do not use boot-up, opening, or splash screens, or screenshots from beta or unreleased products.
- Do not alter screenshots except to resize the entire screenshot.
- Do not use only portions/crops of screenshots.
- Do not use screenshots containing third-party content or identifiable individuals.
- Use the full Microsoft product name when referring to the product.
- Include Microsoft's required notice: **"Used with permission from Microsoft."**
- Do not imply Microsoft sponsorship, affiliation, or endorsement.

Official source: https://www.microsoft.com/en-us/legal/intellectualproperty/copyright/permissions

Preserve the original filename and file format. Do not crop, annotate, recolor, recompress, or otherwise modify official screenshots. If resizing is necessary, resize the entire screenshot and retain the original source file where possible.

## Other assets

- User-provided screenshots and project-created diagrams may be stored here when the project has the necessary rights to use them.
- For non-original assets, record the source URL, creator/rightsholder, applicable license or permission, and required attribution.
- Do not assume that every image on Microsoft Learn is automatically covered by the same license as the documentation text. Check repository or page-specific licensing and third-party notices where applicable.

## Attribution and publication

Use a clear figure caption identifying the source. For qualifying Microsoft screenshots, include the required Microsoft notice in the guide's attribution/credits area:

```text
Used with permission from Microsoft.
```

This notice does not imply Microsoft endorsement. Check the current Microsoft guidance again before final publication.
