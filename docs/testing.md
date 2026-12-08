# NDE Customization Testing

## 1. Introduction

Testing is essential for both standard branding and advanced Angular customization.

A successful build does not guarantee that a customization works correctly in NDE.

Testing must verify the actual behavior of the customization in the target environment.

The June 2025 presentation identifies three relevant activities:

- Local testing with `useLocalCustomPackage`
- Proxy-based local testing
- Uploading the customization package to a view

This guide combines those documented approaches with recommended engineering validation practices.

## 2. Testing Levels

NDE customization testing can be divided into:

1. Build validation
2. Local integration testing
3. Functional testing
4. Visual testing
5. Accessibility testing
6. Deployment validation
7. Regression testing

Not every customization requires the same level of testing.

However, component replacement and external integrations generally require more extensive validation than simple branding changes.

## 3. Build Validation

For advanced customization, run:

```bash
npm run build
```

Verify:

- The command succeeds.
- No compilation errors remain.
- The expected ZIP is generated.
- The output corresponds to the configured institution and view.

The June 2025 presentation identifies:

`build-settings.env`

as the configuration file containing institution and view information.

It identifies:

`dist/`

as the expected location of the generated customization ZIP.

### Important

Successful compilation proves that the project builds.

It does not prove that NDE can load or correctly execute the customization.

## 4. Local Testing with useLocalCustomPackage

The June 2025 presentation explicitly identifies local testing using:

`useLocalCustomPackage`

The parameter is associated with the local customization testing workflow.

A commonly referenced form is:

`useLocalCustomPackage=true`

However, the supplied presentations do not provide the complete URL syntax or local server configuration.

Do not assume that adding the parameter alone is sufficient.

### Required Verification

Consult the compatible Custom Module repository for:

- Development server requirements
- URL format
- Local package location
- Port configuration
- Required browser settings

### Testing Goals

Verify:

1. The local customization package loads.
2. Custom components initialize.
3. Expected selectors are recognized.
4. Components appear in the correct locations.
5. Browser console errors are absent.
6. Application functionality remains available.

## 5. Proxy-Based Testing

The June 2025 presentation also identifies proxy-based local testing.

The exact proxy configuration is not provided in the slides.

Follow the matching Custom Module project instructions.

### Testing Goals

Proxy-based testing should confirm:

- Local resources are accessible.
- NDE loads the intended customization.
- Network requests succeed.
- Custom components render correctly.
- The application remains functional.

Do not invent proxy configuration commands based solely on the presentation.

## 6. Component Placement Testing

For advanced customization, verify the selected placement mode.

| Placement | Expected Behavior |
|-----------|-------------------|
| `-before` | Custom component appears before the original |
| `-after` | Custom component appears after the original |
| `-top` | Custom component appears first inside the original |
| `-bottom` | Custom component appears last inside the original |
| No suffix | Custom component replaces the original |

The June 2025 presentation documents these five modes.

The August 2024 presentation documents only before, after, and replacement.

Verify that the target NDE release supports the intended placement mode.

## 7. Functional Testing

Test the affected user journeys.

Depending on the customization, these may include:

- Homepage
- Search
- Brief results
- Full record display
- Navigation
- External links
- User interactions

For replacement components, verify that required original functionality remains available.

## 8. Visual Testing

Verify:

- Layout
- Colors
- Typography
- Icons
- Images
- Spacing
- Responsive behavior
- Theme compatibility

Test at representative desktop, tablet, and mobile viewport widths.

Check for:

- Overlapping elements
- Hidden controls
- Horizontal scrolling
- Truncated content
- Incorrect alignment

## 9. Accessibility Testing

Recommended checks include:

- Keyboard navigation
- Visible focus indicators
- Screen-reader labels
- Semantic HTML
- Color contrast
- Accessible links
- Appropriate heading structure
- Responsive zoom behavior

For multilingual interfaces, verify text direction and reading order.

## 10. Browser Developer Tools

Use browser developer tools to inspect runtime behavior.

### Console

Look for:

- JavaScript exceptions
- Angular errors
- Missing dependencies
- Failed initialization
- Warnings

### Network

Look for:

- Missing JavaScript bundles
- Failed remote-module requests
- Missing assets
- Incorrect URLs
- Content Security Policy failures

### Elements

Inspect:

- Rendered components
- CSS rules
- Custom properties
- SVG icons
- DOM structure

Do not interpret the presence of a DOM element as proof that it is a supported NDE extension point.

## 11. External Integration Testing

For JavaScript integrations and add-ons:

1. Verify the external service loads.
2. Verify its configuration.
3. Test expected functionality.
4. Test service unavailability.
5. Review privacy and security behavior.
6. Check performance impact.
7. Verify accessibility.

An unavailable external service should not unnecessarily block core discovery functionality.

## 12. Regression Testing

Retest customizations after:

- NDE upgrades
- Custom Module upgrades
- Angular dependency changes
- Theme changes
- Selector changes
- Add-on updates

Pay particular attention to component replacements and customizations that depend on application state.

## 13. Test Evidence

Record:

- NDE version
- Custom Module revision
- Node.js version
- npm version
- Build command
- Build result
- Generated ZIP
- Target institution and view
- Testing method
- Browser
- Expected behavior
- Actual behavior
- Console errors
- Screenshots where useful

A customization should only be described as runtime-verified after its behavior has actually been tested.

## 14. Testing Checklist

### Build

- [ ] Dependencies installed
- [ ] Build successful
- [ ] ZIP generated
- [ ] Institution/view verified

### Runtime

- [ ] Package loads
- [ ] Components initialize
- [ ] Selectors work
- [ ] Placement is correct
- [ ] No blocking console errors

### Functionality

- [ ] Required behavior works
- [ ] Original functionality preserved
- [ ] Navigation works
- [ ] External links work

### Visual and Accessibility

- [ ] Desktop tested
- [ ] Mobile tested
- [ ] Keyboard tested
- [ ] Contrast checked
- [ ] Supported languages tested

### Deployment

- [ ] Target view verified
- [ ] Previous package preserved
- [ ] Production smoke test completed
- [ ] Rollback approach documented

## 15. References

Primary source:

NDE Customization Concept, June 2025.

Relevant slides: 18–19.

Supporting sources:

NDE Customization Concept, August 2024, slides 18–19.

NDE Customization Best Practices, 2025, slides 3–6.

The detailed test checklist is recommended engineering practice, not a verbatim procedure from the presentations.

Related documentation:

- [Setup](setup.md)
- [Components and Selectors](components-and-selectors.md)
- [Deployment](deployment.md)
- [Troubleshooting](troubleshooting.md)
