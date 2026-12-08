# NDE Customization Overview

## 1. Introduction

The Primo Next Discovery Experience (NDE) provides a customization framework that allows libraries to adapt the discovery interface to their institutional requirements.

Customization can range from simple visual changes, such as modifying colors and logos, to advanced functionality implemented through custom Angular components.

The customization architecture is designed to support extensions without requiring modifications to the core NDE application.

This separation allows institutions to maintain their customizations independently while reducing dependencies on internal application implementation details.

However, customizations must use supported configuration options and extension points. Not every part of the NDE interface is necessarily customizable.

This guide introduces the available approaches, explains when to use each one, and identifies important compatibility considerations.

---

## 2. Customization Approaches

NDE provides three main customization approaches:

1. Standard Branding
2. Advanced Customization
3. Third-Party Add-ons

These approaches address different requirements and involve different levels of technical complexity.

### 2.1 Standard Branding

Standard branding allows institutions to customize the appearance of NDE without developing Angular components.

Typical customizations include:

- Library logos
- Color themes
- Custom CSS
- Homepage backgrounds
- Homepage HTML content
- Headers and footers
- SVG icons
- Resource-type thumbnails
- Favicons
- Page titles and labels

Standard branding is generally the recommended starting point for visual customization.

It uses a customization package containing static resources.

A typical asset structure is:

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

The package may contain additional files, including language-specific resources.

Not every directory or file is required for every customization.

#### When to use standard branding

Choose standard branding when the requirement involves:

- Changing the appearance of existing interface elements
- Applying institutional branding
- Adding static content to supported areas
- Replacing supported icons or images
- Adjusting colors and typography through supported styling mechanisms

Standard branding does not require building an Angular application.

For detailed instructions, see:

[Themes and Branding](themes-and-branding.md)

[Homepage, Header, and Footer](homepage-header-footer.md)

[Icons and Images](icons-and-images.md)

---

### 2.2 Advanced Customization

Advanced customization allows developers to implement custom Angular components and integrate them into supported NDE locations.

This approach is intended for requirements that cannot be satisfied through standard configuration or branding.

Examples include:

- Adding custom interface components
- Extending supported NDE components
- Inserting content before or after existing components
- Inserting content inside supported components
- Replacing supported components with custom implementations

Advanced customization uses Angular and Webpack Module Federation.

Custom components are developed and compiled separately from the core NDE application.

NDE dynamically loads the customization module at runtime.

This architecture allows custom functionality to be maintained independently of the main application.

#### Component extension points

Advanced customization depends on extension points exposed by NDE.

A developer cannot assume that every Angular component can be extended or replaced.

The customization framework identifies supported locations through component selectors.

Custom implementations are associated with these selectors through component mappings.

Depending on the supported extension point and NDE version, a customization may:

- Insert content before a component
- Insert content after a component
- Insert content at the top of a component
- Insert content at the bottom of a component
- Replace a component

The June 2025 presentation documents these placement options.

The earlier August 2024 presentation describes a smaller set of placement options.

Therefore, developers should verify placement support against the deployed NDE version.

#### When to use advanced customization

Choose advanced customization when:

- The requirement cannot be implemented through standard branding
- A supported component extension point exists
- Custom Angular functionality is necessary
- The implementation requires component-level integration

Before starting development:

1. Identify the component to customize.
2. Verify that the component exposes a supported extension point.
3. Determine the correct selector.
4. Identify the supported placement options.
5. Confirm compatibility with the target NDE version.

If no supported extension point exists, investigate documented alternatives before attempting implementation.

For detailed instructions, see:

[Architecture](architecture.md)

[Components and Selectors](components-and-selectors.md)

---

### 2.3 Third-Party Add-ons

Third-party add-ons allow libraries to integrate functionality developed by external providers.

These providers may include:

- Commercial vendors
- Library consortia
- Community developers
- Other integration providers

NDE supports an add-on configuration mechanism that allows compatible integrations to be loaded dynamically.

Add-ons are configured through:

Configuration > Discovery > Other > Add-on Configuration

The configuration may include:

- Add-on identification
- External module location
- Provider-specific configuration
- JSON configuration parameters

The exact requirements depend on the add-on provider.

#### When to use an add-on

Choose an add-on when:

- A supported integration already exists
- A vendor provides an NDE-compatible extension
- The required functionality is maintained externally
- Developing a custom Angular component would duplicate an existing solution

Before enabling an add-on, verify:

1. Compatibility with the target NDE release.
2. Provider documentation.
3. Required configuration.
4. Security and privacy implications.
5. Expected behavior if the external service is unavailable.

For detailed instructions, see:

[JavaScript and Add-ons](javascript-and-addons.md)

---

## 3. Choosing the Right Customization Approach

The following table provides general guidance.

| Requirement | Recommended Approach |
|-------------|----------------------|
| Change library logo | Standard Branding |
| Change interface colors | Standard Branding |
| Customize homepage content | Standard Branding |
| Add a custom header or footer | Standard Branding |
| Replace supported icons | Standard Branding |
| Customize resource thumbnails | Standard Branding |
| Add standalone JavaScript | Standard Branding |
| Insert a custom Angular component | Advanced Customization |
| Replace a supported Angular component | Advanced Customization |
| Integrate a vendor-provided extension | Third-Party Add-on |
| Customize a component without an extension point | Requires investigation |

The preferred approach is generally the simplest supported mechanism that satisfies the requirement.

Avoid introducing advanced customization when standard configuration is sufficient.

---

## 4. Customization Architecture at a Glance

NDE customization separates the core application from institution-specific extensions.

The architecture consists of several elements.

### Core NDE Application

The main NDE application provides:

- Discovery interface
- Search functionality
- Record display
- Navigation
- Application state
- Standard Angular components

The core application is maintained independently of institutional customizations.

### Customization Package

A customization package contains institution-specific resources.

Depending on the customization approach, it may include:

- CSS
- HTML
- JavaScript
- Images
- SVG icons
- Angular components
- Compiled customization modules

### Custom Angular Module

Advanced customizations are implemented through a separate Angular project.

The project is compiled into artifacts that can be dynamically loaded by NDE.

Webpack Module Federation enables this integration.

### Component Mapping

Component mappings associate NDE customization selectors with custom Angular implementations.

The mapping determines which custom component is associated with a supported NDE extension point.

### Runtime Integration

When NDE loads, the customization framework can load the configured customization resources.

For supported component extension points, the framework can render the corresponding custom implementation.

The exact runtime behavior depends on the deployed NDE version and customization configuration.

For architectural details, see:

[Architecture](architecture.md)

---

## 5. Standard Branding Versus Advanced Customization

Although both approaches customize the same interface, they operate at different levels.

| Characteristic | Standard Branding | Advanced Customization |
|----------------|-------------------|------------------------|
| Primary purpose | Appearance and static content | Component-level functionality |
| Angular development | Not required | Required |
| Custom CSS | Supported | Supported |
| Custom HTML | Supported in designated areas | Supported through Angular templates |
| Custom JavaScript | Supported through custom.js | Supported within Angular components |
| Component replacement | Not its primary mechanism | Supported where an extension point exists |
| Build process | Static package preparation | Angular compilation |
| Technical complexity | Lower | Higher |
| Upgrade sensitivity | Depends on changes | Generally higher |

Advanced customization offers greater flexibility but introduces additional maintenance responsibilities.

Custom components may depend on framework versions, supported selectors, and application behavior.

For this reason, advanced customization should be used only when necessary.

---

## 6. JavaScript Customization

NDE provides an `assets/js/custom.js` file for loading standalone JavaScript.

This mechanism can be useful for integrations that do not require direct Angular component customization.

For example, it may be used to load an external chat service.

However, an important distinction exists:

**The custom.js file is not the mechanism for attaching custom Angular components to NDE extension points.**

For component-level customization, use the advanced customization framework.

External JavaScript should also be reviewed for:

- Security
- Privacy
- Content Security Policy compatibility
- Accessibility
- External service availability
- Performance impact

See:

[JavaScript and Add-ons](javascript-and-addons.md)

---

## 7. Migration from Existing Primo Customizations

Institutions migrating from earlier Primo interfaces should review their existing customizations.

An existing Primo VE customization package should not be assumed to work unchanged with NDE.

Differences may include:

- Application architecture
- Component structure
- Available selectors
- CSS classes
- JavaScript integration
- Customization package structure
- Supported extension mechanisms

A recommended migration process is:

1. Inventory existing customizations.
2. Identify the business requirement behind each customization.
3. Determine whether NDE provides equivalent functionality through configuration.
4. Identify customizations that require standard branding.
5. Identify customizations that require advanced Angular development.
6. Verify supported extension points.
7. Reimplement only what remains necessary.
8. Test against the target NDE environment.

Avoid automatically reproducing legacy implementation techniques when a supported NDE mechanism is available.

---

## 8. Version Compatibility

NDE customization architecture has evolved.

The supplied presentations document different implementation versions.

### August 2024

The August 2024 presentation describes:

- Angular 16
- Webpack Module Federation
- Dynamic component loading
- An earlier component mapping approach
- Before, after, and replacement customization

### June 2025

The June 2025 presentation describes:

- Angular 19
- Webpack Module Federation
- Updated component mapping
- Additional placement options
- Updated development workflow

### 2025 Best Practices

The Best Practices presentation focuses primarily on:

- Standard branding
- Customization package structure
- Material 3 themes
- Homepage customization
- Headers and footers
- Icons and images
- JavaScript
- Third-party add-ons

### Important

These presentations describe the customization framework at different points in time.

They do not establish the current NDE runtime version.

Before implementing an advanced customization:

- Verify the target NDE release.
- Check the corresponding Custom Module project.
- Verify Angular compatibility.
- Confirm supported component selectors.
- Test the intended customization behavior.

See:

[Best Practices](best-practices.md)

---

## 9. Known Limitations

The customization framework provides flexibility, but it is not unrestricted.

### Not Every Component Is Customizable

Advanced customization depends on supported extension points.

If a component does not expose an appropriate extension point, direct component customization may not be supported.

### Internal Implementation Details May Change

Customizations that depend on undocumented DOM structures, CSS classes, or internal Angular behavior may be sensitive to upgrades.

Prefer documented customization mechanisms.

### Framework Compatibility Matters

Advanced customizations depend on the Angular and build-tool versions supported by the relevant NDE customization project.

Do not assume examples written for older versions will compile unchanged.

### External Integrations Introduce Dependencies

Third-party scripts and add-ons depend on external providers.

Their availability, security requirements, and compatibility must be considered.

### Some Requirements May Need Product Changes

If a requirement cannot be implemented using supported configuration or extension points, it may require:

- A documented workaround
- A support case
- A product enhancement request

Do not assume that an unsupported customization can be implemented safely through arbitrary DOM manipulation.

---

## 10. Recommended Development Workflow

A reliable customization workflow begins with understanding the requirement rather than immediately writing code.

### Step 1: Define the Requirement

Identify:

- What should change?
- Where should the change appear?
- Which users or views are affected?
- Is the change visual or functional?

### Step 2: Select the Customization Approach

Determine whether the requirement can be implemented through:

1. Standard configuration
2. Standard branding
3. Advanced customization
4. Third-party add-on

### Step 3: Verify Support

For advanced customization:

- Identify the relevant NDE component.
- Verify its extension point.
- Confirm the selector.
- Confirm the supported placement mechanism.

### Step 4: Implement

Use the appropriate customization package or Angular project.

Keep the implementation focused on the required behavior.

### Step 5: Test

Validate:

- Functionality
- Appearance
- Responsive behavior
- Accessibility
- Browser compatibility
- Language-specific behavior
- Integration failures

### Step 6: Deploy

Build and upload the customization package using the supported deployment process.

Verify the result in the target environment.

### Step 7: Maintain

Record:

- NDE version
- Custom Module version
- Customization changes
- Dependencies
- Testing results
- Known limitations

Retest after relevant NDE upgrades.

---

## 11. Getting Started

Developers who are new to NDE customization should begin with the following documentation.

### For Standard Branding

1. [Themes and Branding](themes-and-branding.md)
2. [Homepage, Header, and Footer](homepage-header-footer.md)
3. [Icons and Images](icons-and-images.md)
4. [Deployment](deployment.md)

### DE Customization Concept, June 2025
- NDE Customization Concept, August 12, 2024
- NDE Customization Best Practices, 2025

The June 2025 presentation is prioritized for advanced customization architecture.

The 2025 Best Practices presentation is prioritized for standard branding and configuration.

The August 2024 presentation is retained primarily for historical context and version comparisons.

Additional development resource:

[Ex Libris NDE Custom Module Repository](https://github.com/ExLibrisGroup/customModule)

For implementation details, continue with architecture.md.
