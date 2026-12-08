# NDE Icons and Images

## 1. Introduction

Primo NDE supports customization of several image resources through the standard customization package.

These include:

- SVG interface icons
- Browser favicon
- Resource-type thumbnails
- Library logo

The 2025 Best Practices presentation documents the relevant asset locations and naming conventions.

## 2. Asset Structure

Typical structure:

```text
assets/
├── icons/
│   ├── custom_icons.svg
│   └── favicon.ico
└── images/
    ├── library-logo.png
    └── icon_<resource_type_code>.png
```

Use the exact supported filenames.

## 3. Custom SVG Icons

NDE supports overriding default SVG icons through:

`assets/icons/custom_icons.svg`

The customization works by defining SVG symbols whose identifiers match the icons used by NDE.

### Identifying an Icon

The Best Practices presentation describes the following procedure:

1. Open NDE in a browser.
2. Open browser developer tools.
3. Inspect the icon.
4. Locate its `mat-icon` element.
5. Find the `data-mat-icon-name` attribute.
6. Record the icon identifier.

The identifier is used as the SVG symbol ID.

### Example

The presentation demonstrates overriding the icon identified as:

`Search`

The following SVG is based on the source example.

```xml
<?xml version="1.0" encoding="UTF-8"?>

<svg
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink"
  width="0"
  height="0"
>
  <symbol
    id="Search"
    height="24px"
    viewBox="0 -960 960 960"
    width="24px"
  >
    <path
      d="M440-240q116 0 198-81.5T720-520q0-116-82-198t-198-82q-117 0-198.5 82T160-520q0 117 81.5 198.5T440-240Zm0-280Zm0 160q-83 0-147.5-44.5T200-520q28-70 92.5-115T440-680q82 0 146.5 45T680-520q-29 71-93.5 115.5T440-360Zm0-60q55 0 101-26.5t72-73.5q-26-46-72-73t-101-27q-56 0-102 27t-72 73q26 47 72 73.5T440-420Zm0-40q25 0 42.5-17t17.5-43q0-25-17.5-42.5T440-580q-26 0-43 17.5T380-520q0 26 17 43t43 17Zm0 300q-75 0-140.5-28.5t-114-77q-48.5-48.5-77-114T80-520q0-74 28.5-139.5t77-114.5q48.5-49 114-77.5T440-880q74 0 139.5 28.5T694-774q49 49 77.5 114.5T800-520q0 64-21 121t-58 104l159 159-57 56-159-158q-47 37-104 57.5T440-160Z"
    />
  </symbol>
</svg>
```

The SVG path is preserved from the Best Practices presentation.

The formatting has been normalized.

The example has not been runtime-tested against a specific NDE version.

### Important

The symbol ID must match the icon identifier used by NDE.

For example:

```xml
<symbol id="Search">
```

If the identifier does not match, the override may not be applied.

Do not assume that every icon can be overridden using an arbitrary name.

## 4. Custom Favicon

The favicon is the icon displayed in the browser tab.

Use:

`assets/icons/favicon.ico`

Replace the default file with the institution's favicon.

### Recommendations

- Use a recognizable design.
- Ensure it remains readable at small sizes.
- Use the required ICO format.
- Test in supported browsers.
- Account for browser favicon caching.

## 5. Resource-Type Thumbnails

NDE displays resource-type thumbnails when a record does not have a cover image.

These fallback thumbnails can be customized.

Use the filename pattern:

`icon_<resource_type_code>.png`

Place the files under:

`assets/images/`

### Example

For books:

`assets/images/icon_book.png`

This example is explicitly documented in the 2025 Best Practices presentation.

### Important

The resource-type code must match the code used by NDE.

Do not assume that the displayed resource-type label is always identical to the underlying code.

Verify the required code before creating the file.

## 6. Library Logo

Use:

`assets/images/library-logo.png`

The clickable destination is configured separately through:

View Configuration > General > Logo Clickable URL

See [Themes and Branding](themes-and-branding.md).

## 7. Image Design Recommendations

Use images that are:

- Appropriately sized
- Optimized for web delivery
- Visually consistent
- Accessible
- Compatible with responsive layouts

Avoid excessively large image files.

For SVG assets, use trusted content and remove unnecessary metadata or scripts.

## 8. Accessibility

Icons and images must not reduce accessibility.

Consider:

- Contrast
- Icon recognizability
- Screen-reader labels
- Keyboard interaction
- Meaning conveyed only through color
- Decorative versus informative images

Replacing an icon does not automatically update the accessible name of its associated control.

Verify the complete control in the browser.

## 9. Testing

### SVG Icons

1. Inspect the original icon.
2. Identify its `data-mat-icon-name`.
3. Add the matching SVG symbol.
4. Upload the customization package.
5. Reload NDE.
6. Verify the replacement.
7. Check the browser console.

### Resource Thumbnails

1. Identify a record without a cover image.
2. Confirm its resource-type code.
3. Add the corresponding thumbnail.
4. Upload the package.
5. Verify the fallback image.

### Favicon

1. Replace `favicon.ico`.
2. Upload the package.
3. Open the view.
4. Verify the browser-tab icon.
5. Account for browser caching.

## 10. Troubleshooting

### Custom Icon Does Not Appear

Check:

- `custom_icons.svg` location
- SVG syntax
- Symbol ID
- `data-mat-icon-name`
- Uploaded package
- Browser console

### Thumbnail Does Not Change

Check:

- Resource-type code
- Filename
- PNG format
- Asset location
- Whether a cover image is already available

### Favicon Does Not Change

Check:

- Filename
- ICO format
- Browser cache
- Correct target view

## 11. Best Practices

- Prefer supported asset overrides.
- Preserve exact icon identifiers.
- Avoid modifying internal NDE icon code.
- Optimize image sizes.
- Use accessible icon designs.
- Test after NDE upgrades.
- Keep original assets available for rollback.

## 12. References

Primary source:

NDE Customization Best Practices, 2025.

Relevant slides: 10, 13, 14.

Related documentation:

- [Themes and Branding](themes-and-branding.md)
- [Testing](testing.md)
- [Deployment](deployment.md)
