# NDE Themes and Branding

## 1. Introduction

Primo NDE provides several mechanisms for customizing the visual appearance of the discovery interface.

These include:

- Built-in color themes
- Custom Material 3 themes
- CSS system variable overrides
- Library logos
- Custom branding assets

The recommended approach is to use the simplest supported customization mechanism that satisfies the institution's requirements.

For most libraries, standard branding is sufficient.

Advanced Angular customization is required when generating and integrating a complete custom Material 3 theme.

## 2. Built-in Color Themes

NDE provides predefined color themes through View Configuration.

Navigate to:

View Configuration > Manage Customization Package

Select a color from the available theme options.

The selected primary color determines a coordinated palette used throughout the interface.

The palette includes:

- Primary colors
- Lighter shades
- Darker shades
- Contrast colors
- Focus indicators
- Selected states

These colors affect interface elements such as:

- Buttons
- Toolbars
- Links
- Navigation controls
- Selection indicators

### Recommended Approach

Start with an existing theme before creating a custom one.

Built-in themes reduce the amount of custom CSS required and generally simplify maintenance.

## 3. Custom Material 3 Themes

The 2025 Best Practices presentation describes generating a custom Material 3 theme.

This approach requires the advanced NDE customization project.

Repository:

https://github.com/ExLibrisGroup/customModule

### Theme Inputs

The theme generator supports the following inputs:

| Input | Purpose |
|-------|---------|
| Primary | Main institutional brand color |
| Secondary | Supporting color palette |
| Tertiary | Additional accent palette |
| Neutral | Neutral surfaces and backgrounds |
| Output directory | Location of generated theme files |
| System variables | Whether CSS system variables are generated |
| Theme mode | Light, dark, or both |

### Example Generator Inputs

The Best Practices presentation demonstrates:

```text
Primary color: #1eba18

Secondary color:
Leave blank to generate automatically

Tertiary color:
Leave blank to generate automatically

Neutral color:
Leave blank to generate automatically

Output directory:
src/app/styles/

Use system-level variables:
yes

Theme mode:
light
```

These are example values, not recommended colors for every institution.

### Theme Generation

Follow the theme generation instructions provided by the compatible Custom Module project:

https://github.com/ExLibrisGroup/customModule#creating-your-own-color-theme

The generated theme must be integrated into:

`_customized-theme.scss`

The exact generation command and integration syntax depend on the repository version.

Do not assume that commands from older Angular Material versions remain compatible.

## 4. Custom CSS

For smaller visual adjustments, use:

`assets/css/custom.css`

This mechanism allows institutions to override selected CSS properties without generating a complete theme.

### Example: Override the Primary Color

```css
:root {
  --sys-primary: #b51a57;
}
```

The example is based on the 2025 Best Practices presentation.

**Correction:** The presentation shows `root` without the leading colon. The valid CSS root pseudo-class is `:root`.

### Understanding CSS Variables

CSS custom properties provide reusable values for interface styling.

For example:

```css
:root {
  --sys-primary: #b51a57;
}
```

The `--sys-primary` variable controls the primary color wherever the active NDE theme references that variable.

Do not assume that every Angular Material variable is exposed or supported for customization.

### Finding Available Variables

The Best Practices presentation recommends inspecting:

`ndecolor-theme-*.css`

Use browser developer tools to identify variables applied by the active theme.

Recommended process:

1. Open NDE in a browser.
2. Open developer tools.
3. Inspect the element to customize.
4. Identify its computed styles.
5. Locate the relevant CSS custom properties.
6. Test the proposed override.
7. Add the verified override to `custom.css`.

Avoid relying on undocumented CSS classes when a supported theme variable is available.

## 5. Customizing the Library Logo

The library logo is configured through the customization package.

Place the image at:

`assets/images/library-logo.png`

Use the exact filename.

### Making the Logo Clickable

Navigate to:

View Configuration > General

Configure:

`Logo Clickable URL`

This setting determines the destination when users click the library logo.

The logo image and clickable URL are configured separately.

### Logo Recommendations

Use an appropriately sized image with:

- Clear institutional branding
- Good contrast
- Suitable resolution
- Minimal unnecessary whitespace
- Appropriate transparent background when needed

Test the logo at desktop and mobile widths.

The 2025 Best Practices presentation references the official logo and thumbnail guidelines.

## 6. Theme Compatibility

The source presentations describe different approaches.

### August 2024 and June 2025

The earlier presentations describe Angular Material theming using Sass palettes and mixins.

A source-derived example is:

```scss
.custom-nde-theme {
  @include nde-mixins.generate-color-variables(
    $primary-palette,
    $accent-palette,
    $warn-palette
  );

  @include mat.all-component-themes($mat-custom-theme);
}
```

This example is historical.

It is not a complete standalone stylesheet and has not been verified against the current Custom Module project.

### 2025 Best Practices

The newer presentation emphasizes:

- Material 3
- Generated color palettes
- CSS system variables
- `_customized-theme.scss`

### Recommendation

Prefer the Material 3 approach documented in the 2025 Best Practices presentation when working with the corresponding project version.

Do not combine older Sass examples with newer Material 3 configuration without checking compatibility.

## 7. Accessibility

Theme customization must preserve usability.

Verify:

- Text contrast
- Link visibility
- Keyboard focus indicators
- Selected states
- Disabled states
- Hover states
- Error messages
- Mobile appearance

A visually attractive theme is not necessarily accessible.

Use appropriate accessibility testing tools and review the relevant WCAG requirements.

## 8. Testing

After applying branding changes:

1. Open the homepage.
2. Perform a search.
3. Open a full record.
4. Test navigation and interactive controls.
5. Verify the logo.
6. Inspect CSS variables.
7. Check responsive layouts.
8. Test keyboard navigation.
9. Verify accessibility contrast.
10. Repeat for supported languages.

For advanced themes, also verify that the generated theme is included in the compiled customization package.

## 9. Troubleshooting

### Theme Does Not Change

Check:

- Correct customization package
- Correct target view
- CSS file location
- CSS syntax
- Browser cache
- Variable name
- CSS specificity

### Custom Color Is Not Applied

Verify that the intended component actually uses the overridden CSS variable.

### Generated Theme Does Not Load

Check:

- Theme generation output
- `_customized-theme.scss`
- Build errors
- Generated package contents
- Runtime loading errors

### Logo Does Not Appear

Verify:

`assets/images/library-logo.png`

Also check that the correct customization package was uploaded.

### Logo Is Not Clickable

Check the `Logo Clickable URL` field in View Configuration.

## 10. Best Practices

- Prefer built-in themes when possible.
- Use Material 3 for supported advanced theming.
- Keep CSS overrides minimal.
- Avoid undocumented internal selectors.
- Test accessibility.
- Test responsive layouts.
- Verify behavior after upgrades.
- Preserve the previous working customization package.

## 11. References

Primary source:

NDE Customization Best Practices, 2025

Relevant slides: 7–10.

Supporting sources:

NDE Customization Concept, June 2025, slide 15.

NDE Customization Concept, August 2024, slide 15.

Related documentation:

- [Overview](overview.md)
- [Development Setup](setup.md)
- [Testing](testing.md)
- [Deployment](deployment.md)
