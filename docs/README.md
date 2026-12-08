# Primo NDE Customization Guide

A comprehensive guide to customizing the Primo Next Discovery Experience (NDE).

This documentation helps library developers and administrators understand the NDE customization architecture, configure their development environment, create custom components, customize the user interface, test changes, troubleshoot problems, and deploy customization packages.

## Documentation

### Getting Started

1. [Overview](overview.md)
   - Introduction to NDE customization
   - Standard branding versus advanced customization
   - Third-party add-ons
   - Choosing the appropriate customization approach

2. [Architecture](architecture.md)
   - Angular architecture
   - Webpack Module Federation
   - Custom modules and dynamic loading
   - Component extension points
   - Application state and NgRx

3. [Development Setup](setup.md)
   - Prerequisites
   - Obtaining the NDE Custom Module project
   - Installing dependencies
   - Configuring the development environment
   - Building customization packages
   - Local development options

### Creating Customizations

4. [Components and Selectors](components-and-selectors.md)
   - Creating Angular components
   - Supported customization selectors
   - Component mapping
   - Before, after, top, and bottom placement
   - Replacing existing components
   - Component customization limitations

5. [Themes and Branding](themes-and-branding.md)
   - Built-in themes
   - Material 3 color palettes
   - Custom CSS
   - CSS variables
   - Library logos
   - Branding recommendations

6. [Homepage, Header, and Footer](homepage-header-footer.md)
   - Customizing the homepage
   - Homepage backgrounds
   - Adding custom HTML
   - Headers and footers
   - Multilingual customization
   - Page titles and labels

7. [Icons and Images](icons-and-images.md)
   - Custom SVG icons
   - Overriding existing icons
   - Resource-type thumbnails
   - Favicons
   - Image customization

8. [JavaScript and Add-ons](javascript-and-addons.md)
   - Using custom.js
   - Loading external JavaScript
   - Integrating third-party services
   - Chat integrations
   - Vendor add-ons
   - Add-on configuration

### Testing and Deployment

9. [Testing](testing.md)
   - Local customization testing
   - useLocalCustomPackage
   - Proxy-based testing
   - Browser developer tools
   - Component verification
   - Accessibility and responsive testing

10. [Deployment](deployment.md)
    - Building customization packages
    - Configuring institution and view identifiers
    - Generating distribution ZIP files
    - Uploading customization packages
    - Deployment validation
    - Rollback considerations

### Support and Recommendations

11. [Troubleshooting](troubleshooting.md)
    - Build failures
    - Missing custom components
    - Selector mapping problems
    - CSS and theme issues
    - JavaScript loading problems
    - Add-on integration issues
    - Known limitations
    - Support and enhancement requests

12. [Best Practices](best-practices.md)
    - Recommended customization approaches
    - Maintaining compatibility
    - Minimizing upgrade risks
    - Accessibility considerations
    - Security recommendations
    - Version compatibility
    - Known documentation gaps

---

## Customization Approaches

NDE supports three main customization approaches.

| Approach | Purpose | Typical Use Cases |
|----------|---------|-------------------|
| Standard Branding | Customize the appearance of NDE using configuration and static assets | Logos, colors, homepage, headers, footers, icons |
| Advanced Customization | Extend or replace supported Angular components | Custom UI components, additional functionality, component replacement |
| Third-Party Add-ons | Integrate functionality provided by external vendors | Chat services, library integrations, community extensions |

### Standard Branding

Standard branding uses a customization package containing static resources.

Typical structure:

```text
assets/
├── css/
│   └── custom.css
├── header-footer/
│   ├── header.html
│   └── footer.html
├── homepage/
│   ├── homepage.css
│   └── homepage_background.svg
├── icons/
│   ├── custom_icons.svg
│   └── favicon.ico
├── images/
│   └── library-logo.png
└── js/
    └── custom.js
```

The exact files depend on the required customizations.

Standard branding generally does not require Angular development.

See [Themes and Branding](themes-and-branding.md).

### Advanced Customization

Advanced customization enables developers to extend or replace supported NDE Angular components.

The architecture uses:

- Angular
- Webpack Module Federation
- Custom Angular modules
- Component selector mappings
- Supported component extension points

Custom components are developed separately from the NDE application and dynamically loaded at runtime.

Not every NDE component necessarily exposes a customization extension point.

Before implementing a customization, verify that the requested component supports the required extension.

See [Architecture](architecture.md) and [Components and Selectors](components-and-selectors.md).

### Third-Party Add-ons

NDE supports integrations provided by vendors and other external contributors.

Add-ons are configured through:

Configuration > Discovery > Other > Add-on Configuration

The required configuration depends on the add-on provider.

See [JavaScript and Add-ons](javascript-and-addons.md).

---

## Development Resources

### NDE Custom Module

The NDE Custom Module project provides the development foundation for advanced Angular customization.

Repository:

[ExLibrisGroup/customModule](https://github.com/ExLibrisGroup/customModule)

Clone the repository:

```bash
git clone https://github.com/ExLibrisGroup/customModule.git
```

Enter the project directory:

```bash
cd customModule
```

Install dependencies:

```bash
npm install
```

Build the project:

```bash
npm run build
```

Before running these commands, verify the Node.js, npm, and Angular versions required by the checked-out repository.

See [Development Setup](setup.md).

---

## Compatibility and Versioning

NDE customization has evolved across multiple releases.

The source presentations describe different versions and implementation approaches.

| Topic | August 2024 | June 2025 / Best Practices |
|-------|-------------|----------------------------|
| Angular | Angular 16 | Angular 19 |
| Component mapping | Older module-based mapping | customComponentMappings.ts |
| Component placement | Before, after, replacement | Before, after, top, bottom, replacement |
| Themes | Angular Material Sass configuration | Material 3 customization guidance |

These differences are historical observations from the source material.

They should not be interpreted as confirmation of the currently deployed NDE version.

Always verify compatibility with the target NDE release and the corresponding Custom Module project.

See [Best Practices](best-practices.md).

---

## Important Limitations

### Supported Extension Points

Advanced customization depends on extension points exposed by NDE.

A customization cannot automatically be attached to any arbitrary Angular component.

Before developing a component:

1. Identify the NDE component to customize.
2. Verify that a supported extension point exists.
3. Determine the appropriate selector.
4. Check whether insertion or replacement is supported.
5. Validate the behavior against the target NDE version.

If an extension point is unavailable, investigate documented alternatives or consider a support case or enhancement request.

### JavaScript Customization

The `assets/js/custom.js` file is intended for standalone JavaScript loaded with the NDE interface.

It is not a replacement for Angular component customization.

Use the appropriate extension mechanism for each requirement.

### Migration from Previous Primo Customizations

Existing Primo VE customization packages should not be assumed to work unchanged with NDE.

Review and migrate customizations using the NDE-supported package structure and extension mechanisms.

---

## Documentation Sources

This documentation consolidates three presentations:

1. **NDE Customization Concept, June 2025**
   - Architecture
   - Angular 19
   - Webpack Module Federation
   - Component customization
   - Selector mappings
   - Development workflow

2. **NDE Customization Concept, August 12, 2024**
   - Earlier architecture
   - Angular 16
   - Initial component customization model
   - Historical implementation examples

3. **NDE Customization Best Practices, 2025**
   - Standard branding
   - Themes and colors
   - Homepage customization
   - Headers and footers
   - Icons and images
   - JavaScript
   - Add-ons

### Source Priority

When the presentations overlap or disagree, this documentation follows these rules:

1. Prefer the 2025 Best Practices presentation for standard branding and configuration.
2. Prefer the June 2025 presentation for advanced customization architecture and development.
3. Retain August 2024 information where it provides useful historical context.
4. Explicitly document conflicting instructions.
5. Do not assume that historical examples remain compatible with current NDE releases.

### Code Example Verification

Code examples are preserved or normalized from the supplied presentations where possible.

However, examples extracted from presentations are not automatically considered runtime-verified.

Before production use:

- Verify compatibility with the deployed NDE version.
- Check the corresponding Custom Module repository.
- Confirm selectors and extension points.
- Build and test the customization.
- Validate the behavior in the target environment.

---

## Recommended Learning Path

For developers new to NDE customization:

1. Read [Overview](overview.md).
2. Understand the [Architecture](architecture.md).
3. Complete [Development Setup](setup.md).
4. Learn about [Components and Selectors](components-and-selectors.md).
5. Create and test a simple customization.
6. Review [Testing](testing.md).
7. Follow [Deployment](deployment.md).
8. Apply the recommendations in [Best Practices](best-practices.md).

For experienced developers, start with the relevant customization guide and review the compatibility notes before implementation.

---

## Documentation Maintenance

This documentation should evolve alongside NDE releases.

When updating the documentation:

- Record version-specific changes.
- Keep examples aligned with supported APIs.
- Clearly distinguish verified behavior from assumptions.
- Document known limitations.
- Avoid introducing undocumented selectors or unsupported extension mechanisms.
- Validate examples before marking them as tested.

The goal is to provide practical, accurate, and maintainable guidance for NDE customization.
