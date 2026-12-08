# NDE Customization Development Setup

## 1. Introduction

This guide explains how to prepare a development environment for advanced Primo Next Discovery Experience (NDE) customization.

Advanced customization allows developers to create Angular components that extend or replace supported NDE interface components.

The development workflow uses the NDE Custom Module project, maintained in the Ex Libris GitHub repository.

The general process is:

1. Install the required development tools.
2. Download or clone the Custom Module project.
3. Install project dependencies.
4. Configure institution and view identifiers.
5. Build the customization package.
6. Test the customization locally.
7. Upload the package to the target NDE view.

This guide focuses on preparing the environment. Component implementation is covered in [Components and Selectors](components-and-selectors.md).

---

## 2. Prerequisites

Advanced NDE customization requires familiarity with:

- TypeScript
- Angular
- HTML
- CSS/SCSS
- JavaScript
- npm

Developers should understand basic Angular component development before implementing complex customizations.

### 2.1 Required Development Tools

| Tool | Purpose |
|------|---------|
| Git | Download and maintain the customization project |
| Node.js | JavaScript runtime and build environment |
| npm | Install dependencies and execute build scripts |
| Angular CLI | Generate and manage Angular components |
| Visual Studio Code | Recommended development editor |
| Browser Developer Tools | Inspect and debug customizations |

### Important: Version Compatibility

The source presentations describe different Angular versions:

| Presentation | Angular Version |
|-------------|-----------------|
| August 2024 | Angular 16 |
| June 2025 | Angular 19 |

These are historical references.

The currently required Angular, Node.js, and npm versions must be verified against the Custom Module repository version used for development.

Do not assume that installing the latest Node.js or Angular CLI version will produce a compatible environment.

Use the project's package configuration and documented prerequisites.

---

## 3. Installing Development Tools

The following commands demonstrate how to verify that the necessary tools are available.

### 3.1 Git

Install Git using the appropriate package manager or installer for your operating system.

Official website:

https://git-scm.com/

Verify the installation:

```bash
git --version
```

The command should display the installed Git version.

### 3.2 Node.js and npm

Download Node.js from:

https://nodejs.org/

Choose a version compatible with the target Custom Module project.

Verify Node.js:

```bash
node --version
```

Verify npm:

```bash
npm --version
```

Both commands should return version information.

### 3.3 Angular CLI

Angular CLI provides commands for generating components and working with Angular projects.

The CLI version must be compatible with the project's Angular dependencies.

Before installing a global CLI version, inspect the Custom Module project's `package.json`.

If Angular CLI is installed locally, it can generally be invoked through `npx`.

For example:

```bash
npx ng version
```

Run this command from the project directory after installing dependencies.

Avoid installing an arbitrary global Angular CLI version.

### 3.4 Visual Studio Code

Visual Studio Code is a recommended editor for Angular development.

Download:

https://code.visualstudio.com/

Useful capabilities include:

- TypeScript editing
- Angular development
- Integrated terminal
- Git integration
- Debugging
- Code navigation

---

## 4. Obtaining the NDE Custom Module Project

The official NDE customization project is available on GitHub.

Repository:

https://github.com/ExLibrisGroup/customModule

There are two common ways to obtain the project.

### Option A: Clone Using Git

Open a terminal and run:

```bash
git clone https://github.com/ExLibrisGroup/customModule.git
```

Enter the project directory:

```bash
cd customModule
```

Cloning is recommended when developers intend to maintain changes through Git.

### Option B: Download the ZIP

Download the project:

https://github.com/ExLibrisGroup/customModule/archive/refs/heads/main.zip

Extract the archive into a local development directory.

Open the extracted project in Visual Studio Code.

The June 2025 presentation explicitly documents this ZIP-based setup approach.

### Choosing a Repository Version

The repository's default branch may evolve.

For reproducible development:

1. Identify the Custom Module version compatible with the target NDE release.
2. Use the corresponding branch, tag, or commit.
3. Record the selected revision.
4. Avoid upgrading dependencies without verifying compatibility.

The supplied presentations do not define a complete NDE-to-Custom-Module compatibility matrix.

---

## 5. Opening the Project

Open the Custom Module project in Visual Studio Code.

From the project directory:

```bash
code .
```

Alternatively, use:

File > Open Folder

Select the project directory.

### Initial Project Inspection

Before modifying files, inspect:

- `README.md`
- `package.json`
- `package-lock.json`, if present
- `angular.json`, if present
- `build-settings.env`
- The existing source directory
- Available npm scripts

These files help identify the project's build requirements and configuration.

### Important

The exact project structure may change between Custom Module versions.

Do not assume that every file or directory mentioned in historical presentations exists in the current repository.

---

## 6. Installing Dependencies

From the Custom Module project directory, run:

```bash
npm install
```

This command installs the dependencies declared by the project.

The June 2025 presentation explicitly documents `npm install` as part of the development setup.

### Dependency Installation

During installation, npm may report:

- Dependency conflicts
- Unsupported Node.js versions
- Package warnings
- Deprecated packages
- Security advisories

Do not automatically resolve these issues by upgrading Angular or other major dependencies.

First verify whether the installed Node.js and npm versions match the project requirements.

### Reproducible Installation

For projects containing a valid, committed `package-lock.json`, the following command may be preferable for reproducible installations:

```bash
npm ci
```

This is a general npm recommendation, not a command documented in the NDE presentations.

Use it only when the project's lockfile and installation instructions support it.

### Verification

After installation, confirm that npm completed successfully.

You can inspect the installed Angular environment with:

```bash
npx ng version
```

This helps identify the Angular CLI and framework versions available in the project.

---

## 7. Configuring Institution and View

The June 2025 presentation identifies the following configuration file:

`build-settings.env`

This file contains settings used when building the customization package.

### 7.1 Locate the Configuration File

Open:

```text
build-settings.env
```

Inspect its existing configuration entries.

### 7.2 Configure the Target Institution

Update the institution identifier using the format required by the project.

### 7.3 Configure the Target View

Update the view identifier to match the NDE view being customized.

### Important

The exact environment variable names and complete file syntax are not provided in the supplied presentations.

Therefore, this guide intentionally does not invent configuration keys.

Use the entries supplied by the repository version you have checked out.

### Configuration Checklist

Before building, verify:

- The institution identifier is correct.
- The view identifier is correct.
- The selected environment is appropriate.
- The configuration follows the repository's documented format.
- No unrelated settings were modified.

Incorrect institution or view settings can produce a package intended for the wrong target.

---

## 8. Understanding the Project Structure

The advanced customization project contains Angular source code and resources used to generate an NDE customization package.

The precise structure is version-dependent.

The following is a conceptual representation:

```text
customModule/
├── src/
│   └── ...
├── build-settings.env
├── package.json
├── package-lock.json
└── ...
```

This is not an authoritative directory listing.

Consult the checked-out repository for the actual structure.

### Important Areas

#### Angular Source

Contains custom components and supporting TypeScript code.

#### Component Mapping

Associates custom Angular components with supported NDE extension points.

The June 2025 presentation identifies:

`customComponentMappings.ts`

The August 2024 presentation uses an earlier module-based mapping approach.

See [Components and Selectors](components-and-selectors.md).

#### Styles and Themes

Contains styles used by custom components and, where applicable, generated theme definitions.

The 2025 Best Practices presentation describes Material 3 theme generation and integration through:

`_customized-theme.scss`

See [Themes and Branding](themes-and-branding.md).

#### Static Assets

The customization package may include:

```text
assets/
├── css/
├── header-footer/
├── homepage/
├── icons/
├── images/
└── js/
```

These resources support standard branding and can also be included in advanced customization packages.

---

## 9. Building the Customization Package

Once dependencies are installed and the institution/view configuration is complete, build the project.

Run:

```bash
npm run build
```

This is the build command documented in the June 2025 presentation.

### Expected Result

The presentation indicates that the build process generates a customization ZIP file under:

```text
dist/
```

The generated package should reflect the institution and view identifiers configured in:

```text
build-settings.env
```

### Build Verification

After running the build:

1. Confirm that the command completed successfully.
2. Inspect the `dist/` directory.
3. Locate the generated customization ZIP.
4. Verify that its naming and configuration correspond to the intended institution and view.
5. Inspect the ZIP contents if necessary.

Do not assume that a successful build guarantees a working customization.

Compilation verifies the build process, not the runtime behavior inside NDE.

### Build Troubleshooting

If the build fails, check:

- Node.js version
- npm version
- Angular compatibility
- Dependency installation
- TypeScript compilation errors
- Missing imports
- Incorrect configuration
- Build script errors

Avoid changing multiple dependencies simultaneously while troubleshooting.

See [Troubleshooting](troubleshooting.md).

---

## 10. Local Development and Testing

The June 2025 presentation identifies two local testing approaches:

1. `useLocalCustomPackage` URL-parameter testing
2. Proxy-based testing

Both approaches are intended to help developers validate customizations before uploading them to the target view.

The presentation identifies these testing methods but does not provide their complete configuration.

### 10.1 Testing with useLocalCustomPackage

The presentation refers to the URL parameter:

```text
useLocalCustomPackage
```

The parameter is used as part of a local customization testing workflow.

A commonly referenced form is:

```text
useLocalCustomPackage=true
```

However, the supplied presentations do not establish the complete URL syntax, required local server configuration, or exact runtime behavior.

**Do not assume that adding this parameter to an arbitrary NDE URL is sufficient to load a local package.**

Consult the matching Custom Module repository instructions for:

- Required development server
- Local package location
- URL format
- Port configuration
- Browser requirements
- Any necessary supporting settings

### 10.2 Proxy-Based Testing

The June 2025 presentation also identifies proxy-based local testing.

Conceptually, this approach allows developers to work with local customization resources while testing against an NDE environment.

The exact proxy configuration is not documented in the supplied presentations.

Therefore, this guide does not prescribe a proxy command or configuration file.

Follow the instructions provided by the compatible Custom Module project.

### Choosing a Testing Method

| Method | Purpose | Documentation Status |
|--------|---------|----------------------|
| useLocalCustomPackage | Test a local customization package | Mentioned in June 2025; full setup requires verification |
| Proxy mode | Test through a local proxy workflow | Mentioned in June 2025; full setup requires verification |
| Uploaded package | Validate the generated package in the target view | Documented as part of the deployment workflow |

---

## 11. Creating the First Custom Component

Once the development environment is working, developers can create an Angular component.

The June 2025 presentation demonstrates:

```bash
ng g c NdeRecommendationCustom
```

This command generates an Angular component using Angular CLI.

The generated files and component registration behavior depend on the Angular project version.

### Example Component

The June 2025 presentation shows a component with the selector:

```typescript
selector: 'nde-recommendations-custom'
```

The custom component is then associated with an NDE extension point through component mapping.

### Important Distinction

Creating an Angular component does not automatically integrate it into NDE.

The developer must also:

1. Identify a supported NDE extension point.
2. Determine the correct customization selector.
3. Configure the component mapping.
4. Build the customization package.
5. Test the component in NDE.

### Historical Command Difference

The August 2024 presentation uses:

```bash
ng g c NdeRecommendationCustom --module=custom1-module
```

The June 2025 presentation uses:

```bash
ng g c NdeRecommendationCustom
```

Follow the command appropriate to the checked-out project structure.

Do not combine instructions from different Angular project generations without checking compatibility.

See [Components and Selectors](components-and-selectors.md).

---

## 12. Preparing for Component Mapping

The June 2025 presentation identifies:

```text
customComponentMappings.ts
```

as the file used to associate custom Angular components with NDE customization selectors.

The mapping uses a TypeScript `Map`.

Example:

```typescript
export const selectorComponentMap = new Map<string, any>([
  [
    'nde-recommendations',
    NdeRecommendationsCustomComponent
  ]
]);
```

This is a source-derived example.

It is not a complete standalone implementation.

The component must be imported and registered according to the project's requirements.

The selector must correspond to an actual supported NDE extension point.

### Placement Options

The June 2025 presentation documents:

| Suffix | Behavior |
|--------|----------|
| `-before` | Insert before the NDE component |
| `-after` | Insert after the NDE component |
| `-top` | Insert as the first element inside the component |
| `-bottom` | Insert as the last element inside the component |
| No suffix | Replace the NDE component |

Placement support must be verified against the target NDE release.

Detailed implementation instructions are provided in [Components and Selectors](components-and-selectors.md).

---

## 13. Standard Branding Without Angular Development

Not every customization requires the advanced development environment.

For visual customization, institutions can use the standard NDE customization template.

The 2025 Best Practices presentation documents obtaining this template through View Configuration.

### Standard Package Structure

The template contains a view-specific directory.

The view identifier follows the format:

```text
<institution_code>-<view_code>
```

Customization assets are placed under:

```text
assets/
```

For example:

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

Standard branding does not require compiling Angular components.

For these changes, use the appropriate standard customization package rather than introducing unnecessary Angular code.

See:

- [Themes and Branding](themes-and-branding.md)
- [Homepage, Header, and Footer](homepage-header-footer.md)
- [Icons and Images](icons-and-images.md)

---

## 14. Development Environment Verification

Before beginning advanced customization development, verify the environment.

### Tools

- [ ] Git is installed.
- [ ] Node.js is installed.
- [ ] npm is installed.
- [ ] Node.js is compatible with the selected project.
- [ ] Angular CLI is available through the project.
- [ ] Visual Studio Code or another suitable editor is available.

### Project

- [ ] The Custom Module project has been obtained.
- [ ] The target repository revision is recorded.
- [ ] Project documentation has been reviewed.
- [ ] Dependencies are installed successfully.
- [ ] Institution and view identifiers are configured.
- [ ] No unexpected dependency changes were introduced.

### Build

- [ ] `npm run build` completes successfully.
- [ ] The expected output appears in `dist/`.
- [ ] The generated ZIP corresponds to the intended institution and view.
- [ ] The package structure has been inspected.

### Testing

- [ ] A supported local testing method is configured.
- [ ] The customization package can be loaded.
- [ ] Browser console errors have been reviewed.
- [ ] Custom components render at their intended extension points.
- [ ] The behavior has been tested in the target NDE environment.

---

## 15. Common Setup Problems

### npm install Fails

Possible causes:

- Incompatible Node.js version
- Dependency conflicts
- Registry or network issues
- Unsupported package versions

Recommended approach:

1. Read the exact npm error.
2. Check the Node.js version.
3. Compare it with project requirements.
4. Verify the package configuration.
5. Avoid arbitrary major-version upgrades.

### Angular CLI Version Mismatch

Possible cause:

The installed Angular CLI version differs from the version expected by the project.

Recommended approach:

Use the CLI version declared by the project.

Prefer the locally installed CLI when appropriate.

### Build Completes but No ZIP Appears

Check:

1. Build output messages.
2. The configured output directory.
3. Institution and view settings.
4. Build scripts in `package.json`.
5. The repository's build instructions.

The June 2025 presentation expects output under `dist/`, but the exact output layout may vary between project versions.

### Custom Component Does Not Appear

Check:

1. Whether the target component exposes a supported extension point.
2. Whether the selector is correct.
3. Whether the custom component is registered.
4. Whether the component mapping is correct.
5. Whether the correct package was built and loaded.

### Local Testing Does Not Work

Check:

- The local testing method is configured correctly.
- Required development services are running.
- The URL parameters are correct.
- Proxy settings match the project instructions.
- Browser network requests complete successfully.

Do not assume that a successful Angular build confirms local runtime integration.

---

## 16. Recommended Development Practices

### Keep the Environment Reproducible

Record the versions of:

- Node.js
- npm
- Angular
- Custom Module repository
- NDE release

### Use Version Control

Keep custom components and configuration changes under Git.

Avoid committing generated files unless the repository workflow requires them.

### Preserve Working Configurations

Before changing build configuration or dependencies, preserve the last known working version.

### Separate Development and Production

Test customizations before deploying them to a production view.

### Avoid Unnecessary Dependency Upgrades

Do not upgrade Angular or Webpack dependencies merely because newer versions are available.

Compatibility with the target NDE environment is more important than using the latest versions.

### Verify Runtime Behavior

A successful build is only one validation step.

The customization must also load and behave correctly inside NDE.

---

## 17. Quick Setup Reference

For developers familiar with Angular, the essential setup sequence is:

### Clone the Project

```bash
git clone https://github.com/ExLibrisGroup/customModule.git
```

### Enter the Project Directory

```bash
cd customModule
```

### Review the Project

Inspect:

```text
README.md
package.json
build-settings.env
```

### Install Dependencies

```bash
npm install
```

### Configure the Target

Edit:

```text
build-settings.env
```

Set the institution and view identifiers according to the repository instructions.

### Build

```bash
npm run build
```

### Verify Output

Inspect:

```text
dist/
```

Confirm that the expected customization ZIP was generated.

### Test

Use a supported local testing workflow or upload the package to an appropriate test view.

---

## 18. References

### NDE Customization Concept, June 2025

Primary source for:

- Angular 19 architecture
- Custom Module repository
- Development environment setup
- `build-settings.env`
- `npm install`
- `npm run build`
- Distribution ZIP generation
- Local testing methods
- Angular component generation
- Component mapping

Relevant slides: 4, 11–14, 17–20.

### NDE Customization Concept, August 12, 2024

Historical source for:

- Angular 16
- Earlier component generation syntax
- Earlier module-based component mapping
- Development setup workflow

Relevant slides: 4, 11–14, 17–19.

### NDE Customization Best Practices, 2025

Primary source for:

- Standard branding packages
- Advanced customization packages
- Customization assets
- Development workflow overview
- Material 3 theming requirements

Relevant slides: 3–9.

### Official Development Repository

[Ex Libris NDE Custom Module](https://github.com/ExLibrisGroup/customModule)

### Next Steps

Once the environment is configured and the initial build succeeds, continue with:

[Components and Selectors](components-and-selectors.md)
