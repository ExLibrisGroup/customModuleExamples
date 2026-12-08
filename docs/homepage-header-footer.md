# NDE Homepage, Header, Footer, and Page Titles

## 1. Introduction

Primo NDE supports customization of several common interface areas without requiring Angular development.

These include:

- Homepage background
- Homepage content
- Homepage styling
- Header
- Footer
- Language-specific content
- Page titles and labels

These customizations use the standard NDE customization package.

## 2. Customization Package Structure

Homepage resources belong under:

`assets/homepage/`

Header and footer resources belong under:

`assets/header-footer/`

Typical structure:

```text
assets/
├── homepage/
│   ├── homepage_background.svg
│   ├── homepage.css
│   └── homepage_<language_code>.html
└── header-footer/
    ├── header.html
    ├── footer.html
    ├── header_<language_code>.html
    └── footer_<language_code>.html
```

The exact files depend on the institution's language configuration.

## 3. Homepage Background

To customize the homepage background, use:

`assets/homepage/homepage_background.svg`

The 2025 Best Practices presentation identifies this filename as the supported background image resource.

### Recommendations

Use an SVG that:

- Scales across screen sizes
- Does not obscure search controls
- Maintains sufficient contrast
- Avoids excessive visual complexity
- Has a reasonable file size

Test the result on desktop and mobile devices.

## 4. Homepage HTML

NDE supports adding HTML content below the search box on the landing page.

Use:

`assets/homepage/homepage_<language_code>.html`

Replace `<language_code>` with the appropriate language identifier.

The 2025 Best Practices presentation emphasizes providing the relevant file for each supported language.

### Example Homepage Content

The following is an illustrative HTML example:

```html
<section class="library-homepage-content">
  <h2>Welcome to the Library</h2>

  <p>
    Search books, articles, journals, and other
    resources available through our library.
  </p>

  <nav aria-label="Library resources">
    <ul>
      <li>
        <a href="/library-services">
          Library Services
        </a>
      </li>
      <li>
        <a href="/research-help">
          Research Help
        </a>
      </li>
    </ul>
  </nav>
</section>
```

This example is original documentation content, not code extracted from the presentations.

Replace the URLs with valid institutional destinations.

### Recommendations

- Use semantic HTML.
- Keep content concise.
- Avoid unnecessary scripts.
- Ensure links are accessible.
- Provide language-specific translations.
- Test content at different viewport widths.

## 5. Homepage CSS

Use:

`assets/homepage/homepage.css`

This file controls styling specific to the homepage.

### Example

```css
.library-homepage-content {
  max-width: 960px;
  margin: 2rem auto;
  padding: 1rem;
}

.library-homepage-content h2 {
  margin-bottom: 1rem;
}

.library-homepage-content ul {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 0;
  list-style: none;
}
```

This is an illustrative stylesheet.

It should be adapted and tested against the actual homepage HTML.

## 6. Homepage Heading

The 2025 Best Practices presentation identifies the label:

`nde.landing.header`

This label can be customized through the relevant code table.

Use the supported NDE label configuration rather than manipulating the heading through JavaScript.

## 7. Custom Header

Headers provide a location for common information displayed at the top of the NDE interface.

Use:

`assets/header-footer/header.html`

For language-specific headers:

`assets/header-footer/header_<language_code>.html`

### Example

```html
<header class="library-custom-header">
  <p>
    Welcome to the University Library
  </p>
</header>
```

This is an illustrative example.

### Recommendations

Headers should:

- Avoid duplicating existing navigation
- Remain accessible
- Work on mobile devices
- Avoid excessive height
- Preserve the usability of NDE search and navigation

## 8. Custom Footer

Footers provide a location for information displayed at the bottom of the interface.

Use:

`assets/header-footer/footer.html`

For language-specific footers:

`assets/header-footer/footer_<language_code>.html`

### Source-Derived Footer Example

The following example is normalized from the 2025 Best Practices presentation.

```html
<footer
  style="
    text-align: center;
    padding: 1em;
    background-color: #f2f2f2;
    font-size: 0.9em;
  "
>
  <p>
    <a
      href="/privacy-policy.html"
      target="_blank"
      rel="noopener noreferrer"
    >
      Privacy Policy
    </a>
    |
    <a
      href="/accessibility-statement.html"
      target="_blank"
      rel="noopener noreferrer"
    >
      Accessibility Statement
    </a>
    |
    <a
      href="/terms-of-use.html"
      target="_blank"
      rel="noopener noreferrer"
    >
      Terms of Use
    </a>
  </p>

  <p>&copy; 2025 Your Library Name</p>
</footer>
```

### Normalization Notes

The original presentation contains a malformed document-type fragment.

It has been removed because this file represents a footer fragment rather than a complete HTML document.

The `rel="noopener noreferrer"` attributes were added as a security improvement for links opening in new tabs.

Replace all example URLs and institutional information.

## 9. Multilingual Customization

NDE supports language-specific homepage, header, and footer content.

Examples:

```text
homepage_<language_code>.html
header_<language_code>.html
footer_<language_code>.html
```

Use the language codes configured for the institution.

Do not assume a particular language-code format without verifying the NDE configuration.

### Recommendations

For every enabled language:

1. Provide translated content.
2. Verify that the correct file loads.
3. Test text direction.
4. Check responsive layout.
5. Verify accessibility.
6. Test links.

For right-to-left languages, pay particular attention to alignment, reading order, and mixed-direction content.

## 10. Page Titles

The 2025 Best Practices presentation documents page-title customization through:

Configuration > Discovery > Display Configuration > Labels

Use the Header/Footer Titles Labels code table.

### Supported Labels Documented in the Presentation

| Label | Example Value |
|-------|---------------|
| `main.title` | `Discovery` |
| `main.description` | `Discovery - {{query}}` |
| `nui.full.display.title` | `Primo by Ex Libris` |
| `nui.brief.title` | `{{recordTitle}} - {{institutionName}}` |

These values are taken from the 2025 Best Practices presentation.

### Dynamic Placeholders

Some labels include placeholders such as:

```text
{{query}}
{{recordTitle}}
{{institutionName}}
```

These placeholders are replaced with contextual information where supported.

Preserve placeholder syntax when editing labels.

## 11. Testing

After making changes:

- Verify homepage background.
- Verify homepage HTML.
- Verify homepage CSS.
- Verify header.
- Verify footer.
- Verify language-specific files.
- Verify page titles.
- Test desktop and mobile layouts.
- Test keyboard navigation.
- Check accessibility.
- Verify links.

## 12. Troubleshooting

### Homepage Content Does Not Appear

Check:

- Filename
- Language code
- Package structure
- Uploaded package
- HTML syntax

### Header or Footer Does Not Appear

Verify the files are located under:

`assets/header-footer/`

Check whether the expected language-specific variant exists.

### CSS Is Not Applied

Verify:

`assets/homepage/homepage.css`

Inspect browser developer tools for missing resources or conflicting rules.

### Page Title Is Incorrect

Check the configured label and preserve the required placeholders.

## 13. Best Practices

- Use supported homepage and header/footer files.
- Keep HTML semantic and accessible.
- Provide translations for supported languages.
- Avoid excessive content above search controls.
- Avoid injecting scripts into static HTML fragments.
- Keep external links current.
- Test all major NDE pages.
- Retest after upgrades.

## 14. References

Primary source:

NDE Customization Best Practices, 2025.

Relevant slides: 11, 12, 16.

Related documentation:

- [Themes and Branding](themes-and-branding.md)
- [Icons and Images](icons-and-images.md)
- [Testing](testing.md)
- [Deployment](deployment.md)
