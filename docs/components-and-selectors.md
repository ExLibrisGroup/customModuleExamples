# NDE Components and Customization Selectors

## 1. Introduction

Advanced Primo Next Discovery Experience (NDE) customization allows developers to extend or replace supported Angular components without modifying the core NDE application.

The customization framework uses:

- Angular components
- Supported NDE extension points
- Component selectors
- Component mapping
- Placement modifiers
- Dynamically loaded customization modules

The fundamental requirement is that the target NDE component must expose a supported customization extension point.

Creating a custom Angular component does not automatically make it possible to attach that component anywhere in the NDE interface.

This guide explains how to identify supported customization locations, create custom components, configure selector mappings, and validate the resulting behavior.

---

## 2. How Component Customization Works

NDE customization separates the original application component from the institution-developed customization.

The general process is:

1. An NDE component exposes a customization extension point.
2. A developer creates a custom Angular component.
3. The developer associates the custom component with an NDE selector.
4. The customization package is compiled.
5. NDE loads the customization module.
6. The customization framework applies the custom component at the supported location.

Depending on the mapping, the custom component may be inserted relative to the original component or replace it.

### Conceptual Example

Consider the NDE recommendations component.

The standard application contains:

`NdeRecommendationsComponent`

A developer creates:

`NdeRecommendationsCustomComponent`

The developer then maps the custom component to the supported recommendations extension point.

Conceptually:

```text
NDE Recommendations Component
           |
           v
Supported Customization Hook
           |
           v
Component Selector Mapping
           |
           v
Custom Angular Component
           |
           v
Customized NDE Interface
```

The exact runtime implementation is managed by NDE.

Developers should use the supported customization framework rather than attempting to reproduce its internal loading behavior.

---

## 3. Supported Extension Points

### 3.1 What Is an Extension Point?

An extension point is a location in the NDE application where a custom Angular component can be integrated.

Extension points are explicitly supported by the application.

The June 2025 presentation describes the use of `BaseCustomDirective` to enable customization on selected NDE components.

### 3.2 BaseCustomDirective

The presentation shows the following Angular component decorator pattern:

```typescript
@Component({
  selector: '...',
  templateUrl: '...',
  styleUrls: ['...'],
  hostDirectives: [BaseCustomDirective]
})
```

This is a partial source-derived example.

It illustrates how an NDE component can expose customization support.

It is not a complete standalone Angular component.

### 3.3 Important Limitation

Not every NDE component necessarily includes `BaseCustomDirective`.

Therefore, not every component can automatically be extended or replaced.

Before developing a customization:

1. Identify the relevant NDE component.
2. Verify that the component exposes a supported customization hook.
3. Identify the correct selector.
4. Determine which placement options are supported.
5. Confirm compatibility with the deployed NDE version.

### 3.4 Where to Find Supported Selectors

The supplied presentations demonstrate selectors but do not provide a complete catalog of supported NDE customization selectors.

Potential sources for verification include:

- Official NDE customization documentation
- The compatible Custom Module repository
- Published customization examples
- Supported extension-point documentation
- Product support guidance

Do not assume that an Angular selector observed in browser developer tools is automatically a supported customization selector.

The component must expose the required customization mechanism.

---

## 4. Creating a Custom Angular Component

The June 2025 presentation demonstrates creating a regular Angular component.

### 4.1 Generate the Component

From the Custom Module project directory:

```bash
ng g c NdeRecommendationCustom
```

If Angular CLI is installed locally, the equivalent invocation may be:

```bash
npx ng g c NdeRecommendationCustom
```

The exact generated files depend on the Angular CLI and project configuration.

### 4.2 Historical Command Difference

The August 2024 presentation uses:

```bash
ng g c NdeRecommendationCustom --module=custom1-module
```

The June 2025 presentation uses:

```bash
ng g c NdeRecommendationCustom
```

This difference is important.

The older command explicitly references an Angular module.

The newer command does not.

Do not assume that the older module-based command is compatible with the current Custom Module project.

Inspect the checked-out repository and follow its component generation conventions.

### 4.3 Example Component

The June 2025 presentation demonstrates a component using the selector:

`nde-recommendations-custom`

The following example preserves the documented component structure while normalizing TypeScript syntax:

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

This is an illustrative component definition.

The actual generated filenames, imports, and registration requirements depend on the Custom Module project version.

### 4.4 Component Template

A minimal illustrative template could contain:

```html
<div class="custom-recommendations">
  <h2>Library Recommendations</h2>
  <p>Additional library recommendations can appear here.</p>
</div>
```

This HTML is an original documentation example, not a verified excerpt from the presentations.

### 4.5 Component Styles

An illustrative stylesheet could contain:

```scss
.custom-recommendations {
  padding: 1rem;
}

.custom-recommendations h2 {
  margin-bottom: 0.5rem;
}
```

This is an original styling example.

It does not depend on undocumented NDE CSS classes.

### 4.6 Important

At this stage, the custom Angular component exists only in the customization project.

It has not yet been connected to an NDE extension point.

That connection is established through component mapping.

---

## 5. Understanding Component Selectors

There are two selector concepts developers must distinguish.

### 5.1 Custom Angular Component Selector

The Angular component decorator defines the selector used to identify the custom component.

Example:

```typescript
selector: 'nde-recommendations-custom'
```

This identifies the institution-developed Angular component.

### 5.2 NDE Customization Selector

The component mapping identifies the NDE extension point.

Example:

```typescript
'nde-recommendations'
```

This identifies the location in NDE where the custom component should be applied.

### 5.3 Why the Difference Matters

The two selectors serve different purposes.

| Selector | Purpose |
|----------|---------|
| `nde-recommendations-custom` | Identifies the custom Angular component |
| `nde-recommendations` | Identifies the NDE customization extension point |

The mapping connects them.

A common mistake is assuming that the custom component's Angular selector must be identical to the NDE extension-point selector.

The June 2025 example demonstrates that they can differ.

---

## 6. Component Mapping

### 6.1 Mapping File

The June 2025 presentation identifies the following file:

`customComponentMappings.ts`

This file contains mappings between NDE customization selectors and custom Angular components.

### 6.2 Mapping Structure

The presentation uses a TypeScript `Map`.

The following example preserves the documented mapping structure:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations',
    NdeRecommendationsCustomComponent
  ]
]);
```

This example is based on the June 2025 presentation.

The component class must be imported or otherwise made available according to the project's structure.

### 6.3 Understanding the Mapping

The mapping contains:

**Key**

```typescript
'nde-recommendations'
```

The supported NDE customization selector.

**Value**

```typescript
NdeRecommendationsCustomComponent
```

The custom Angular component class.

### 6.4 Component Imports

In a typical TypeScript project, the custom component must be imported before it can be referenced.

For example:

```typescript
import { NdeRecommendationsCustomComponent }
  from './path-to-component/recommendations-custom.component';
```

The import path above is a placeholder.

It is not a verified path from the NDE Custom Module repository.

Use the actual path generated by the project.

### 6.5 Multiple Mappings

A TypeScript `Map` can contain multiple entries.

Conceptually:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations-before',
    NdeRecommendationsCustomComponent
  ],
  [
    'another-supported-selector-after',
    AnotherCustomComponent
  ]
]);
```

The second selector and component are illustrative placeholders.

They do not represent a verified NDE extension point.

Only use selector names confirmed to be supported by the target NDE version.

---

## 7. Component Placement Options

The June 2025 presentation documents five placement modes.

These are controlled through suffixes appended to the NDE customization selector.

| Placement | Suffix | Behavior |
|-----------|--------|----------|
| Before | `-before` | Insert before the original NDE component |
| After | `-after` | Insert after the original NDE component |
| Top | `-top` | Insert as the first element inside the original component |
| Bottom | `-bottom` | Insert as the last element inside the original component |
| Replace | No suffix | Replace the original NDE component |

The suffix is applied to the mapping selector.

It is not a required suffix for the custom Angular component's own selector.

### 7.1 Before

Use:

`-before`

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations-before',
    NdeRecommendationsCustomComponent
  ]
]);
```

Expected behavior:

```text
Custom Recommendations Component
--------------------------------
Original NDE Recommendations Component
```

The custom component appears before the original component.

### 7.2 After

Use:

`-after`

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations-after',
    NdeRecommendationsCustomComponent
  ]
]);
```

Expected behavior:

```text
Original NDE Recommendations Component
--------------------------------------
Custom Recommendations Component
```

The custom component appears after the original component.

### 7.3 Top

Use:

`-top`

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations-top',
    NdeRecommendationsCustomComponent
  ]
]);
```

Expected behavior:

```text
Original NDE Recommendations Component
|
+-- Custom Component
|
+-- Original Component Content
```

The custom component is inserted as the first element inside the original component.

### 7.4 Bottom

Use:

`-bottom`

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations-bottom',
    NdeRecommendationsCustomComponent
  ]
]);
```

Expected behavior:

```text
Original NDE Recommendations Component
|
+-- Original Component Content
|
+-- Custom Component
```

The custom component is inserted as the last element inside the original component.

### 7.5 Replacement

Use the selector without a placement suffix.

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations',
    NdeRecommendationsCustomComponent
  ]
]);
```

Expected behavior:

```text
Custom Recommendations Component
```

The custom component replaces the original NDE component.

### Important Replacement Considerations

Replacement may remove functionality provided by the original component.

Before using replacement:

1. Understand the original component's behavior.
2. Identify required data and interactions.
3. Determine whether the custom component must reproduce existing functionality.
4. Test keyboard and screen-reader behavior.
5. Test responsive layouts.
6. Verify the result after NDE upgrades.

When the requirement can be satisfied through insertion, insertion is generally preferable to complete replacement.

---

## 8. Version Differences in Placement

The August 2024 presentation documents three placement options:

- Before
- After
- Replacement

The June 2025 presentation documents five:

- Before
- After
- Top
- Bottom
- Replacement

### Compatibility Table

| Placement | August 2024 | June 2025 |
|-----------|-------------|-----------|
| Before | Documented | Documented |
| After | Documented | Documented |
| Top | Not documented | Documented |
| Bottom | Not documented | Documented |
| Replacement | Documented | Documented |

The newer presentation should be prioritized when documenting the June 2025 architecture.

However, this does not guarantee that every deployed NDE environment supports every placement mode.

Verify compatibility with the target release.

---

## 9. Historical Mapping Differences

The presentations also document differences in mapping implementation.

### August 2024

The earlier presentation identifies:

`Custom1-module.modules.ts`

The example mapping uses:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nderecommendations',
    NdeRecommendationsCustomComponent
  ]
]);
```

### June 2025

The newer presentation identifies:

`customComponentMappings.ts`

The example mapping uses:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations',
    NdeRecommendationsCustomComponent
  ]
]);
```

### Differences

| Topic | August 2024 | June 2025 |
|-------|-------------|-----------|
| Mapping file | `Custom1-module.modules.ts` | `customComponentMappings.ts` |
| Example selector | `nderecommendations` | `nde-recommendations` |
| Component generation | Explicit module argument | No module argument |
| Placement modes | Three | Five |

### Recommendation

Prefer the June 2025 mapping approach when documenting that version of the architecture.

However, do not assume that the newer selector is supported in every environment.

The actual extension-point selector must be verified against the deployed NDE release.

---

## 10. Accessing NDE Application Data

Custom Angular components may need information from the NDE application.

For example, a customization may need to display information related to:

- The current search
- Search results
- The displayed record
- User interface state

These are illustrative requirements.

The supplied presentations do not provide a complete public data-access API.

### 10.1 NgRx State Management

The June 2025 presentation states that NDE uses NgRx/Redux for application state management.

It also states that data can be accessed through selectors.

### 10.2 What the Presentations Do Not Specify

The presentations do not establish:

- Public NgRx selector names
- Supported import paths
- State interfaces
- Observable types
- Component input contracts
- Compatibility guarantees

Therefore, this guide does not provide fabricated NgRx imports or selectors.

### 10.3 Recommended Approach

Before implementing state-dependent functionality:

1. Identify the data required by the custom component.
2. Check whether the Custom Module project exposes a supported way to obtain it.
3. Verify the relevant selector or component input.
4. Inspect the expected data type.
5. Implement the integration.
6. Test against the target NDE environment.

Avoid relying on undocumented internal application state.

---

## 11. Component Inputs and Outputs

Angular components commonly communicate through inputs and outputs.

However, the existence of standard Angular input/output mechanisms does not establish that NDE exposes particular values to custom components.

### Important Distinction

There are two separate questions:

1. Can a custom Angular component define its own inputs and outputs?
2. Does the NDE customization framework provide particular inputs or consume particular outputs?

The first is a standard Angular capability.

The second depends on the NDE customization API.

The supplied presentations do not define a complete input/output contract.

### Recommendation

Do not invent properties such as:

```typescript
@Input() record: any;
```

and assume NDE will automatically populate them.

Only use inputs, outputs, and state selectors that are documented or verified for the relevant extension point.

---

## 12. Customizing Search Results

The June 2025 presentation identifies a demonstration involving customization of the brief results page with an external link.

This establishes the demonstration scenario, but the slides do not provide the complete implementation.

### Example Requirement

A library may want to display an additional external resource link near search results.

### Implementation Considerations

Before implementing:

1. Identify the relevant brief-results extension point.
2. Verify the supported selector.
3. Determine whether insertion or replacement is appropriate.
4. Identify the data required to construct the external link.
5. Verify how that data is exposed to the custom component.
6. Implement and test the component.

### Important

This documentation intentionally does not invent a brief-results selector.

The correct selector must be verified from supported NDE documentation or implementation examples.

---

## 13. Customizing Full Record Display

The June 2025 presentation also identifies a demonstration involving the full display details area.

The presentation specifically references selector-based customization.

### Example Requirement

A library may want to add supplementary information to the full record display.

### Implementation Considerations

The developer should determine:

- Which full-display component is involved
- Whether it exposes a customization hook
- Which selector identifies the extension point
- Whether the customization should be inserted or replace existing content
- How the custom component obtains the relevant record data

### Important

The presentations do not provide a complete verified selector catalog for full record display.

Do not assume that arbitrary full-display Angular components support customization.

---

## 14. Choosing Between Insertion and Replacement

The placement mechanism should be selected according to the requirement.

### Use Before or After When

- Adding supplementary information
- Adding external links
- Adding contextual guidance
- Preserving the original component's behavior

### Use Top or Bottom When

- The supported extension point allows internal insertion
- Content must appear inside the original component
- Existing component behavior should remain available

### Use Replacement When

- The requirement cannot be satisfied through insertion
- The extension point explicitly supports replacement
- The replacement component can provide all required behavior
- The additional maintenance burden is acceptable

### Recommended Principle

Use the least invasive supported customization.

This reduces the risk of unintentionally removing existing functionality.

---

## 15. Testing Custom Components

After implementing a custom component, validate it in the target NDE environment.

### 15.1 Build Verification

Run:

```bash
npm run build
```

Confirm that the build succeeds.

Inspect the generated customization package under:

```text
dist/
```

### 15.2 Local Testing

The June 2025 presentation identifies:

- `useLocalCustomPackage` testing
- Proxy-based testing

The exact setup is version-dependent.

Follow the matching Custom Module repository instructions.

### 15.3 Runtime Verification

Verify:

- The customization module loads.
- The custom component initializes.
- The expected selector is recognized.
- The component appears in the intended location.
- The selected placement mode behaves correctly.
- The original component remains available when insertion is used.
- Replacement behaves as expected when selected.

### 15.4 Browser Inspection

Use browser developer tools to inspect:

- Console errors
- Failed network requests
- Missing JavaScript bundles
- Component rendering
- CSS conflicts
- Runtime exceptions

### 15.5 Functional Testing

Test:

- Search results
- Full record display
- Navigation
- Responsive layouts
- Keyboard interaction
- Screen-reader behavior
- Relevant language settings

A successful build alone is not sufficient evidence that the customization works.

---

## 16. Troubleshooting Component Mapping

### Custom Component Does Not Appear

Possible causes:

- Unsupported extension point
- Incorrect selector
- Missing component registration
- Incorrect mapping
- Customization package not loaded
- Runtime JavaScript error

Recommended checks:

1. Confirm that the target extension point is supported.
2. Verify the exact selector.
3. Inspect `customComponentMappings.ts`.
4. Confirm that the component class is available.
5. Verify that the correct package was built.
6. Inspect browser console and network activity.

### Component Appears in the Wrong Location

Possible causes:

- Incorrect placement suffix
- Incorrect mapping selector
- Unsupported placement mode
- Unexpected component layout

Check whether the intended suffix is supported by the deployed NDE version.

### Replacement Removes Important Functionality

This may be expected when replacing the original component.

Review whether the customization should instead use:

- `-before`
- `-after`
- `-top`
- `-bottom`

If replacement is necessary, identify and implement the required functionality explicitly.

### Component Builds but Fails at Runtime

Possible causes:

- Angular dependency incompatibility
- Missing runtime dependency
- Invalid component integration
- Unsupported application API
- Incorrect package configuration

Collect browser console errors and the relevant build information before troubleshooting further.

### Data Is Missing

Do not assume that NDE automatically passes record or search data to custom components.

Verify the supported data-access mechanism for the extension point.

---

## 17. Unsupported Customization Requests

Not every requested customization can be implemented through the current extension framework.

If a supported selector cannot be identified, classify the request before proceeding.

### Supported Customization

A documented extension point exists and supports the required behavior.

Proceed with implementation.

### Supported with Workaround

The exact requested extension point is unavailable, but another documented mechanism satisfies the requirement.

Use the supported alternative.

### Known Limitation

The requested behavior is not supported by the available customization mechanisms.

Explain the limitation.

### Known Bug

The customization is documented as supported but does not behave correctly in the relevant environment.

Collect evidence and investigate the issue.

### Enhancement Request

The requirement needs a new extension point or additional customization capability.

Document the requirement and request product enhancement.

### Requires Support Case

The expected behavior is unclear or a documented capability appears to be malfunctioning.

Collect:

- NDE version
- Institution and view
- Custom Module version
- Selector
- Component mapping
- Reproduction steps
- Browser console errors
- Expected and actual behavior

Do not claim that a customization is supported merely because a similarly named Angular component exists.

---

## 18. Component Development Checklist

Before implementing:

- [ ] The requirement is clearly defined.
- [ ] Standard configuration has been considered.
- [ ] The target NDE component is identified.
- [ ] A supported extension point has been verified.
- [ ] The exact selector is known.
- [ ] The placement mechanism is supported.
- [ ] The required application data is available through a verified mechanism.

During implementation:

- [ ] The component follows the target project's Angular conventions.
- [ ] The component class is correctly registered.
- [ ] The mapping references the correct component.
- [ ] The mapping uses the correct NDE selector.
- [ ] The implementation avoids undocumented internal dependencies.
- [ ] Accessibility requirements are considered.

Before deployment:

- [ ] The project builds successfully.
- [ ] The customization package is generated.
- [ ] The custom component loads in NDE.
- [ ] Placement behavior is verified.
- [ ] Required interactions work.
- [ ] Browser console errors are reviewed.
- [ ] Responsive behavior is tested.
- [ ] Upgrade considerations are documented.

---

## 19. References

### NDE Customization Concept, June 2025

Primary source for:

- `BaseCustomDirective`
- Angular component generation
- `NdeRecommendationsCustomComponent`
- `customComponentMappings.ts`
- `selectorComponentMap`
- `nde-recommendations`
- Component placement suffixes
- NgRx state access
- Local testing approaches

Relevant slides: 11–14, 18–20.

### NDE Customization Concept, August 12, 2024

Historical source for:

- Module-based component generation
- `Custom1-module.modules.ts`
- Earlier selector syntax
- Before/after/replacement placement

Relevant slides: 11–14.

### NDE Customization Best Practices, 2025

Supporting source for:

- Advanced customization requirements
- Angular development
- Customization package structure
- Dynamic component loading

Relevant slides: 3, 5–6.

### Development Repository

[Ex Libris NDE Custom Module](https://github.com/ExLibrisGroup/customModule)

### Related Documentation

- [Architecture](architecture.md)
- [Development Setup](setup.md)
- testing.md
- troubleshooting.md
- best-practices.md
