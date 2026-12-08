# NDE Customization Architecture

## 1. Introduction

The Primo Next Discovery Experience (NDE) customization architecture enables institutions to extend the discovery interface without modifying the core application.

The architecture is based on:

- Angular
- Webpack Module Federation
- Dynamically loaded customization modules
- Component-level extension points
- Selector-based component mapping
- NgRx application state management

The central design principle is separation between the NDE application and institution-specific customization code.

Instead of modifying NDE source code, developers create independent Angular components that can be loaded into supported locations within the application.

This chapter explains how these mechanisms work together.

---

## 2. Why NDE Uses a New Customization Architecture

Earlier Primo customization approaches were designed for a different frontend architecture.

NDE uses modern Angular, which introduces different requirements for component compilation, dependency management, and runtime integration.

Angular applications consist of compiled components.

Custom Angular components therefore cannot simply be injected as arbitrary HTML or JavaScript and expected to participate in Angular's component lifecycle.

NDE addresses this requirement through a customization architecture based on Webpack Module Federation.

### Architectural Goals

The approach is intended to:

1. Separate institutional customizations from the core NDE application.
2. Allow custom Angular components to be compiled independently.
3. Dynamically load customization modules at runtime.
4. Support component-level extensions and replacements.
5. Reduce the need to modify core application code.
6. Provide a consistent customization mechanism.

### Angular Version Compatibility

The source presentations describe different Angular versions:

| Presentation | Angular Version |
|--------------|-----------------|
| August 2024 | Angular 16 |
| June 2025 | Angular 19 |

The June 2025 presentation is the preferred historical reference.

However, these versions describe the architecture at the time of each presentation.

They do not establish the Angular version currently used by NDE.

Always verify compatibility with the deployed NDE release and the corresponding Custom Module project.

---

## 3. Webpack Module Federation

### 3.1 What Is Module Federation?

Webpack Module Federation enables one JavaScript application to load modules provided by another application at runtime.

In NDE, this mechanism allows the core application to load separately compiled customization modules.

The NDE application acts as the host.

The customization package provides remote modules containing custom Angular functionality.

This approach is related to micro-frontend architecture, where independently developed frontend functionality can be integrated into a larger application.

### 3.2 How NDE Uses Module Federation

The June 2025 presentation describes NDE as using Webpack's plugin infrastructure to dynamically load remote modules.

The conceptual process is:

1. NDE starts.
2. NDE identifies configured customization resources.
3. The customization module is loaded dynamically.
4. The module exposes custom Angular components.
5. NDE associates supported extension points with custom implementations.
6. The customized interface is rendered.

This is a conceptual explanation.

The presentations do not specify the complete internal loading sequence, module manifest format, or error-handling implementation.

Those details should be verified against the relevant NDE release.

### 3.3 Benefits

Module Federation provides several architectural advantages.

**Independent development**

Institutions can develop custom components without modifying the NDE application source.

**Separate compilation**

Custom Angular components can be compiled as part of an independent customization project.

**Runtime integration**

The NDE application can dynamically load customization functionality.

**Modularity**

Customizations can be organized into components with distinct responsibilities.

**Extensibility**

The same general infrastructure can support institution-specific modules and compatible external add-ons.

### 3.4 Important Constraints

Module Federation does not automatically make every NDE component customizable.

The framework must expose an appropriate integration point.

Developers must also account for:

- Angular compatibility
- Dependency compatibility
- Supported component selectors
- Customization package configuration
- Runtime loading behavior
- External module availability

The exact dependency-sharing configuration is not documented in the supplied presentations.

Do not assume that independently compiled Angular modules are compatible merely because both use Module Federation.

---

## 4. Main Architectural Components

The customization architecture can be understood as several cooperating parts.

### 4.1 NDE Host Application

The NDE application provides the standard discovery experience.

Its responsibilities include:

- Rendering the discovery interface
- Managing application navigation
- Displaying search results
- Displaying record details
- Managing application state
- Rendering standard Angular components
- Supporting configured customization extension points

The host application determines which locations support component-level customization.

### 4.2 Library Customization Package

A library customization package contains institution-specific resources.

Depending on the customization approach, it may include:

- Static assets
- CSS
- HTML
- JavaScript
- Images
- SVG icons
- Compiled Angular customization modules

The 2025 Best Practices presentation distinguishes between standard branding packages and advanced customization packages.

Standard branding packages primarily contain static assets.

Advanced customization packages contain compiled Angular components together with the relevant assets.

### 4.3 Custom Angular Module

The custom Angular module contains institution-developed components.

These components are built using the NDE Custom Module development project.

Repository:

[Ex Libris Custom Module](https://github.com/ExLibrisGroup/customModule)

The project provides the foundation for building an NDE-compatible customization package.

Developers should use the repository version compatible with their target NDE environment.

### 4.4 Component Extension Points

An extension point is a location in the NDE interface where the customization framework supports attaching a custom component.

The June 2025 presentation describes the use of `BaseCustomDirective` in supported NDE components.

The directive participates in the customization mechanism.

The existence of this directive in the architecture does not mean every NDE component uses it.

### 4.5 Component Selector Mapping

Selector mapping connects a supported NDE customization location with a custom Angular component.

The June 2025 presentation identifies:

`customComponentMappings.ts`

The mapping associates a selector string with a component class.

This mechanism is explained in detail later in this chapter.

---

## 5. Runtime Customization Flow

The June 2025 presentation illustrates runtime customization using an NDE recommendations component.

The conceptual flow is:

```text
NDE Application
      |
      v
Standard NDE Component
      |
      v
Customization Extension Point
      |
      v
Is a matching customization configured?
      |
      +---- No ----> Render standard NDE behavior
      |
      +---- Yes
              |
              v
       Resolve custom component
              |
              v
       Apply configured placement
              |
              v
       Render customized interface
```

This diagram is a simplified representation of the architecture.

It does not document the internal implementation of module discovery, initialization, or failure recovery.

### 5.1 No Customization

When no matching customization is configured, the standard NDE component is used.

### 5.2 Customization Available

When a matching customization is available, the framework can integrate the corresponding custom component.

The result depends on the selector mapping and supported placement mechanism.

For example, a customization may add content before an existing component rather than replacing it.

### 5.3 Complete Replacement

A supported customization mapping without a placement suffix can replace the standard NDE component.

This is a more invasive customization approach.

Replacement should be used carefully because the custom component may need to reproduce behavior otherwise provided by the standard component.

---

## 6. Angular Component Extension Mechanism

### 6.1 BaseCustomDirective

The June 2025 presentation describes adding a host directive to NDE components that support customization.

The relevant source excerpt is:

```typescript
@Component({
  selector: '...',
  templateUrl: '...',
  styleUrls: ['...'],
  hostDirectives: [BaseCustomDirective]
})
```

This is an illustrative excerpt from the presentation.

It is not a complete compilable component.

The actual component selector, template, stylesheet, and imports depend on the NDE implementation.

### 6.2 Purpose

The host directive is part of the mechanism that enables customization functionality to be associated with an NDE component.

The presentation explains that this allows institutions to add functionality or replace supported component behavior.

However, the slides do not define the complete directive API.

Developers should not assume:

- Specific directive inputs
- Specific directive outputs
- Internal lifecycle behavior
- Public access to all host component properties
- Support for arbitrary NDE components

These details require verification against the implementation.

### 6.3 Extension Point Availability

Before creating a custom component, developers should determine whether the intended NDE component exposes a supported customization hook.

If the hook does not exist, creating a selector mapping alone may not be sufficient.

The appropriate response is to investigate supported alternatives or request an extension point.

---

## 7. Creating Custom Angular Components

The June 2025 presentation demonstrates creating a regular Angular component.

Example:

```bash
ng g c NdeRecommendationCustom
```

The generated component is then customized for the required behavior.

### Example Component

The following example is normalized from the June 2025 presentation.

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'nde-recommendations-custom',
  templateUrl: './recommendations-custom.component.html',
  styleUrls: ['./recommendations-custom.component.scss']
})
export class NdeRecommendationsCustomComponent {
}
```

The presentation supplies the component decorator and class structure.

The Angular import and formatting have been normalized for readability.

The example has not been compiled or tested against a particular Custom Module repository version.

### Version Difference

The August 2024 presentation uses:

```bash
ng g c NdeRecommendationCustom --module=custom1-module
```

The June 2025 presentation uses:

```bash
ng g c NdeRecommendationCustom
```

This difference reflects a change in the documented development approach.

Do not assume that either command is appropriate for every version of the Custom Module project.

Use the project structure and Angular configuration supplied with the target repository version.

---

## 8. Component Selector Mapping

### 8.1 Purpose

Selector mapping associates a custom Angular component with an NDE extension point.

The June 2025 presentation identifies the mapping file:

`customComponentMappings.ts`

The mapping uses a TypeScript `Map`.

### 8.2 Example

The following example is based on the June 2025 presentation:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations',
    NdeRecommendationsCustomComponent
  ]
]);
```

The component class must be imported or otherwise available in the mapping file.

This example demonstrates the mapping structure.

It is not a complete standalone implementation.

### 8.3 Selector Meaning

The mapping contains two important elements.

**Selector**

```typescript
'nde-recommendations'
```

Identifies the NDE customization location.

**Component class**

```typescript
NdeRecommendationsCustomComponent
```

Identifies the custom Angular implementation.

The selector must correspond to a supported extension point.

The component class must be correctly registered according to the Custom Module project's architecture.

### 8.4 Important Distinction

The Angular selector declared inside the custom component is not necessarily the same as the selector used to identify the NDE extension point.

For example:

Custom component selector:

```typescript
selector: 'nde-recommendations-custom'
```

Customization mapping selector:

```typescript
'nde-recommendations'
```

These values serve different purposes.

The first identifies the custom Angular component.

The second identifies the NDE location where the custom implementation should be applied.

---

## 9. Component Placement Options

The June 2025 presentation documents five customization placement modes.

| Placement | Selector Suffix | Behavior |
|-----------|-----------------|----------|
| Before | `-before` | Insert before the NDE component |
| After | `-after` | Insert after the NDE component |
| Top | `-top` | Insert as the first element inside the component |
| Bottom | `-bottom` | Insert as the last element inside the component |
| Replace | No suffix | Replace the NDE component |

### 9.1 Before

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations-before',
    NdeRecommendationsCustomComponent
  ]
]);
```

The custom component is inserted before the standard recommendations component.

### 9.2 After

Example selector:

```typescript
'nde-recommendations-after'
```

The custom component is inserted after the standard component.

### 9.3 Top

Example selector:

```typescript
'nde-recommendations-top'
```

The custom component is inserted as the first element within the supported NDE component.

### 9.4 Bottom

Example selector:

```typescript
'nde-recommendations-bottom'
```

The custom component is inserted as the last element within the supported NDE component.

### 9.5 Replacement

Example selector:

```typescript
'nde-recommendations'
```

The custom component replaces the standard NDE component.

### Important Compatibility Note

The August 2024 presentation documents:

- Before
- After
- Replacement

The June 2025 presentation additionally documents:

- Top
- Bottom

Therefore, `-top` and `-bottom` should be treated as version-dependent until verified against the target environment.

### Replacement Risks

Replacing an existing component may remove functionality provided by the standard implementation.

Before using replacement:

1. Understand the original component's behavior.
2. Identify required inputs and application state.
3. Verify that the replacement preserves necessary functionality.
4. Test accessibility and responsive behavior.
5. Validate behavior after upgrades.

Prefer insertion when the requirement can be satisfied without replacing the original component.

---

## 10. Application State and NgRx

### 10.1 State Management

The June 2025 presentation states that NDE uses NgRx/Redux for application state management.

It also indicates that application data can be accessed through selectors.

NgRx provides a structured mechanism for managing state in Angular applications.

Conceptually, application state may contain information relevant to:

- Search context
- Search results
- Record data
- User interface state
- Other application-specific information

These are illustrative categories, not a documented list of exposed NDE state properties.

### 10.2 Accessing State

The presentation identifies selectors as the mechanism for accessing state.

However, it does not provide:

- Supported selector names
- Public selector APIs
- Import paths
- State interfaces
- Observable contracts
- Compatibility guarantees

Therefore, this documentation does not invent an NgRx integration example.

Before accessing application state:

1. Inspect the version-matched Custom Module project.
2. Identify supported state access mechanisms.
3. Verify available selectors.
4. Confirm expected data types.
5. Test subscription and lifecycle behavior.

Avoid relying on undocumented internal store structures.

### 10.3 State Compatibility

Application state structures may evolve between NDE releases.

Customizations that depend directly on internal state properties may require maintenance after upgrades.

Prefer documented interfaces whenever available.

---

## 11. Customization Packages

The 2025 Best Practices presentation distinguishes two main package structures.

### 11.1 Standard Branding Package

Standard branding uses a package containing static assets.

Typical structure:

```text
<institution_code>-<view_code>/
└── assets/
    ├── css/
    ├── header-footer/
    ├── homepage/
    ├── icons/
    ├── images/
    └── js/
```

The exact package structure should follow the template downloaded from NDE View Configuration.

### 11.2 Advanced Customization Package

An advanced customization package includes:

- Compiled Angular customization artifacts
- Static customization assets

Conceptually:

```text
Customization Package
├── assets/
└── compiled customization artifacts
```

This is a conceptual representation, not an exact distribution ZIP layout.

The actual output structure is generated by the Custom Module build process.

Do not manually construct the compiled module structure based only on this diagram.

### 11.3 Build Output

The June 2025 presentation documents:

```bash
npm install
npm run build
```

It also identifies:

`build-settings.env`

as the configuration file containing institution and view information.

The generated customization ZIP is expected under:

`dist/`

See setup.md and deployment.md for the development and deployment workflow.

---

## 12. Third-Party Add-on Architecture

NDE also provides infrastructure for dynamically loading add-ons developed by external stakeholders.

The 2025 Best Practices presentation describes integrations supplied by:

- Vendors
- Consortia
- Community contributors

These add-ons are configured separately from the institution's custom Angular components.

### Add-on Configuration

The documented configuration location is:

Configuration > Discovery > Other > Add-on Configuration

The presentation illustrates add-on configuration using:

- Add-on name
- Add-on URL
- JSON configuration

The precise configuration schema depends on the provider.

### Architectural Distinction

An institution-developed custom module and a vendor add-on may both use dynamic loading infrastructure.

However, they have different configuration and maintenance responsibilities.

**Institution customization module**

Developed and maintained by the institution using the Custom Module project.

**Third-party add-on**

Developed by an external provider and configured according to that provider's instructions.

Do not assume that vendor add-ons use the same component mapping file or development workflow as institution-developed components.

---

## 13. Theming Architecture

NDE uses Angular Material as part of its design system.

The June 2025 presentation describes color palettes and Sass-based theming.

The 2025 Best Practices presentation provides updated guidance based on Material 3.

### Built-in Themes

NDE provides predefined color themes through View Configuration.

These themes apply coordinated colors across interface elements.

### Custom Material 3 Themes

The 2025 Best Practices presentation describes generating custom Material 3 palettes using:

- Primary color
- Secondary color
- Tertiary color
- Neutral color

The generated theme is integrated through the advanced customization project.

The presentation identifies:

`_customized-theme.scss`

as the relevant theme integration file.

### CSS Variables

For smaller adjustments, the presentation documents overriding CSS system variables through:

`assets/css/custom.css`

Example:

```css
:root {
  --sys-primary: #b51a57;
}
```

The `:root` selector is a syntax correction to the example shown in the presentation.

The exact available CSS variables should be verified against the deployed theme.

### Version Considerations

Older presentations contain Angular Material Sass examples that may not match the newer Material 3 workflow.

Prefer the 2025 Best Practices approach when working with the corresponding customization project.

See themes-and-branding.md.

---

## 14. Architectural Limitations

### 14.1 Extension Points Are Required

Advanced customization requires supported integration points.

Creating a custom Angular component does not automatically make it usable anywhere in NDE.

### 14.2 Internal APIs Are Not Automatically Public APIs

The presence of an Angular component, directive, or NgRx selector inside NDE does not establish that it is a supported customization API.

Only documented and verified interfaces should be treated as stable integration points.

### 14.3 Framework Compatibility Must Be Verified

Custom modules must be compatible with the target NDE environment.

The supplied presentations do not define a complete compatibility matrix.

### 14.4 Module Federation Does Not Guarantee Compatibility

Dynamic loading is only one part of integration.

Dependency versions, component contracts, and runtime configuration must also be compatible.

### 14.5 Component Replacement Can Affect Existing Behavior

Replacing a standard component may remove functionality that the custom component does not reproduce.

Replacement requires broader testing than simple insertion.

### 14.6 External Add-ons Introduce Dependencies

Third-party add-ons depend on externally maintained code and services.

Their compatibility, security, and availability should be evaluated before deployment.

---

## 15. Recommended Architectural Practices

### Prefer Configuration Before Code

Use built-in configuration and standard branding whenever they satisfy the requirement.

### Use Supported Extension Points

Do not rely on arbitrary DOM manipulation to reproduce component-level customization.

### Keep Components Focused

Each custom component should address a clear requirement.

Avoid combining unrelated functionality into a single customization component.

### Minimize Internal Dependencies

Avoid relying on undocumented Angular internals, state structures, or CSS classes.

### Prefer Insertion Over Replacement

When possible, add functionality before or after a component rather than replacing its entire implementation.

### Track Compatibility

Record:

- NDE release
- Custom Module repository version
- Angular version
- Customization selectors
- External dependencies

### Validate Runtime Behavior

A successful Angular build does not prove that a customization works in NDE.

Verify actual loading, placement, rendering, and user interaction.

### Plan for Upgrades

Retest customizations after NDE upgrades, particularly when they depend on component mappings or application state.

---

## 16. Architecture Verification Checklist

Before implementing an advanced customization, confirm:

- [ ] The target NDE version is known.
- [ ] A compatible Custom Module project is available.
- [ ] The required NDE component has a supported extension point.
- [ ] The correct customization selector is identified.
- [ ] The required placement mode is supported.
- [ ] The custom Angular component is registered correctly.
- [ ] The component mapping is configured correctly.
- [ ] Any required application data is available through a supported mechanism.
- [ ] The customization builds successfully.
- [ ] The customization loads successfully in NDE.
- [ ] The intended behavior is verified in the browser.
- [ ] Accessibility and responsive behavior are tested.
- [ ] Upgrade and rollback considerations are documented.

If an extension point cannot be verified, classify the requirement as requiring further investigation rather than assuming support.

---

## 17. References

This chapter is based on:

### NDE Customization Concept, June 2025

Primary reference for:

- Angular 19
- Webpack Module Federation
- Dynamic customization loading
- BaseCustomDirective
- Custom Angular components
- customComponentMappings.ts
- Component placement options
- NgRx state management

Relevant slides: 4, 6–7, 11–14, 17–20.

### NDE Customization Concept, August 12, 2024

Historical reference for:

- Angular 16
- Earlier component generation commands
- Earlier mapping file structure
- Initial placement options

Relevant slides: 4, 6–7, 11–15.

### NDE Customization Best Practices, 2025

Primary reference for:

- Standard branding packages
- Advanced customization package structure
- Module Federation overview
- Vendor add-ons
- Material 3 theming

Relevant slides: 3–9, 17.

### Development Repository

[Ex Libris Custom Module](https://github.com/ExLibrisGroup/customModule)

For practical development instructions, continue with setup.md.
