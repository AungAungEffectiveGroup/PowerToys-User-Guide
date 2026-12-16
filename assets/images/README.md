# Image Asset Management

This directory stores image files that are owned by the project or are otherwise cleared for redistribution with this guide.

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

Create a chapter folder when the first approved local asset for that chapter is added. Git does not track empty folders.

## File naming

Use the figure number first, followed by a short descriptive name:

```text
2.1-01-fancyzones-settings.png
2.3-01-awake-icon-animation.gif
4.2-03-mouse-highlighter.png
```

Use lowercase descriptive names and preserve the original image format when practical.

## Markdown embedding

Use paths relative to the Markdown chapter file. For example, from a chapter file under `chapters/02-window-management/`:

```markdown
![FancyZones Settings](../../assets/images/chapter-02/2.1-01-fancyzones-settings.png)

**Figure 2.1-1 – FancyZones Settings.**
```

Animated GIFs can remain animated in GitHub's Markdown view. PDF export generally represents an animation as a static frame.

## Asset acceptance rules

- Project-created diagrams and user-provided screenshots may be stored here when the project has the necessary rights to use them.
- Do not download and redistribute third-party or Microsoft-hosted image files merely because they are publicly viewable.
- Keep existing Microsoft Learn image URLs in chapter Markdown unless a specific asset has been cleared for local redistribution and a deliberate change is approved.
- Do not crop, annotate, or otherwise alter Microsoft product screenshots. Microsoft's published screenshot guidance permits use in documentation and tutorial books subject to its stated restrictions; check the current guidance before publication.
- Exclude screenshots containing identifiable individuals, third-party content, beta-only screens, boot-up/opening/splash screens, or other restricted material.
- Retain source and attribution information for every non-original asset. Where relying on Microsoft's published permission guidelines, include the required statement: `Used with permission from Microsoft.` Do not imply Microsoft sponsorship or endorsement.

## Source register

For each non-original asset, record its source URL, creator/rightsholder, applicable license or permission, and required attribution in the chapter's figure caption or the project's credits record before publication.
