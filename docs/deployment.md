# NDE Customization Deployment

## 1. Introduction

Primo NDE customization packages are associated with specific institution and view configurations.

The deployment workflow differs depending on whether the customization uses:

- Standard branding
- Advanced Angular customization

The 2025 Best Practices presentation describes the package structures.

The June 2025 presentation documents the advanced build workflow.

## 2. Standard Branding Deployment

Standard branding uses a customization package containing static assets.

### Step 1: Download the Template

Navigate to:

View Configuration > Manage Customization Package

Download the NDE customization template.

### Step 2: Extract the Package

The 2025 Best Practices presentation describes the structure:

```text
template_package/
└── <institution_code>-<view_code>/
    └── assets/
        ├── css/
        ├── header-footer/
        ├── homepage/
        ├── icons/
        ├── images/
        └── js/
```

The institution and view identifiers must correspond to the target configuration.

### Step 3: Add Custom Assets

Place files in their supported directories.

Examples:

```text
assets/css/custom.css
assets/images/library-logo.png
assets/icons/custom_icons.svg
assets/homepage/homepage.css
assets/header-footer/footer.html
assets/js/custom.js
```

### Step 4: Prepare the Package

Follow the package structure provided by the downloaded template.

Do not invent a different directory layout.

### Step 5: Upload

Use:

View Configuration > Manage Customization Package

Upload the prepared customization package.

### Step 6: Validate

Open the target NDE view.

Verify the customized resources and relevant user journeys.

## 3. Advanced Customization Deployment

Advanced customization requires building the Angular Custom Module project.

Repository:

https://github.com/ExLibrisGroup/customModule

### Step 1: Configure the Target

Edit:

`build-settings.env`

Set the institution and view identifiers according to the project instructions.

The exact variable names depend on the repository version.

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Build

```bash
npm run build
```

These commands are documented in the June 2025 presentation.

### Step 4: Inspect Build Output

The presentation identifies:

`dist/`

as the output directory containing the generated customization ZIP.

Verify:

- Build success
- ZIP presence
- Institution identifier
- View identifier
- Expected compiled resources
- Expected static assets

### Step 5: Upload

Upload the generated package through the target view's customization-package management interface.

### Step 6: Validate

Verify:

- Customization module loads
- Custom components render
- Selector mappings work
- Placement is correct
- Assets load
- No blocking runtime errors occur

## 4. Package Structure

### Standard Branding

Contains static customization resources.

### Advanced Customization

Contains:

- Compiled Angular customization artifacts
- Static assets

The 2025 Best Practices presentation explicitly distinguishes these package types.

Do not manually infer the exact compiled ZIP structure from conceptual diagrams.

Inspect the generated package and follow the compatible repository instructions.

## 5. Deployment Preparation

Before uploading:

1. Confirm the target institution.
2. Confirm the target view.
3. Record the customization version.
4. Preserve the previous working package.
5. Complete testing.
6. Review browser console errors.
7. Verify external dependencies.
8. Plan rollback.

## 6. Production Validation

After deployment:

- Open the homepage.
- Perform a search.
- Open a full record.
- Verify custom components.
- Verify branding.
- Verify external integrations.
- Test relevant languages.
- Check responsive behavior.
- Review console and network errors.

For advanced customization, verify the intended selector and placement behavior.

## 7. Rollback

The supplied presentations do not document a complete rollback procedure.

A recommended operational practice is to preserve the previous working customization package before deployment.

If a deployment fails:

1. Identify the affected view.
2. Record the observed failure.
3. Stop further changes.
4. Restore the previous package using the supported administrative process.
5. Validate the restored behavior.
6. Investigate the failed package separately.

The exact restore procedure must be verified against the current NDE administration documentation.

## 8. Deployment Troubleshooting

### ZIP Not Generated

Check:

- Build command
- Build errors
- `build-settings.env`
- Output directory
- Repository instructions

### Wrong View Customized

Check institution and view identifiers.

### Custom Component Missing

Check:

- Correct package uploaded
- Supported extension point
- Selector mapping
- Component registration
- Runtime errors

### Static Assets Missing

Check:

- Package directory structure
- Asset filenames
- Language variants
- Browser network requests

### External Add-on Fails

Check the provider's configuration and service availability.

## 9. Deployment Checklist

- [ ] Target institution verified
- [ ] Target view verified
- [ ] Compatible project version selected
- [ ] Dependencies installed
- [ ] Build successful
- [ ] Package inspected
- [ ] Previous package preserved
- [ ] Testing completed
- [ ] Package uploaded
- [ ] Runtime behavior verified
- [ ] Accessibility checked
- [ ] Rollback approach recorded

## 10. References

Primary sources:

NDE Customization Best Practices, 2025, slides 3–6.

NDE Customization Concept, June 2025, slides 18–19.

Supporting source:

NDE Customization Concept, August 2024, slides 18–19.

Related documentation:

- [Setup](setup.md)
- [Testing](testing.md)
- [Troubleshooting](troubleshooting.md)
- [Best Practices](best-practices.md)
