# NDE Customization Troubleshooting

## 1. Introduction

This guide provides a structured approach to troubleshooting Primo NDE customizations.

It covers:

- Development environment problems
- Build failures
- Package loading problems
- Component mapping issues
- Theme and CSS problems
- Missing images and icons
- JavaScript failures
- Add-on integration problems
- Unsupported customization requests

The troubleshooting recommendations combine the documented customization mechanisms with general engineering diagnostic practices.

## 2. Troubleshooting Principles

Before changing code:

1. Identify the exact failure.
2. Determine the affected environment.
3. Record the NDE version.
4. Identify the customization package.
5. Reproduce the problem.
6. Collect browser and build errors.
7. Change one thing at a time.
8. Verify the result.

Avoid modifying multiple dependencies or selectors simultaneously.

## 3. Classifying the Problem

Classify each issue as one of:

| Classification | Meaning |
|----------------|---------|
| Supported customization | Documented mechanism exists |
| Supported with workaround | Alternative supported approach exists |
| Known limitation | Required capability is unavailable |
| Known bug | Supported behavior fails |
| Enhancement request | New capability is required |
| Requires support case | Further product investigation is needed |

Do not classify a problem as a product bug without evidence that the expected behavior is supported.

## 4. Development Environment Problems

### npm install Fails

Check:

- Node.js version
- npm version
- Project dependencies
- Package lockfile
- Network connectivity
- Registry access

Avoid arbitrary dependency upgrades.

### Angular CLI Problems

Verify:

```bash
npx ng version
```

Compare the installed versions with the checked-out Custom Module project requirements.

### Build Fails

Run:

```bash
npm run build
```

Inspect the actual error output.

Possible causes include:

- TypeScript compilation errors
- Missing imports
- Incorrect component registration
- Dependency incompatibility
- Invalid configuration

## 5. Package Problems

### ZIP Not Generated

The June 2025 presentation expects the generated ZIP under:

`dist/`

Check:

- Build success
- Output configuration
- `build-settings.env`
- Institution identifier
- View identifier

### Customization Not Applied

Verify:

1. Correct target view.
2. Correct uploaded package.
3. Correct institution/view identifiers.
4. Successful runtime loading.
5. Browser console errors.
6. Browser network requests.

## 6. Component Mapping Problems

### Component Does Not Appear

Check:

- Supported extension point
- Exact selector
- Mapping file
- Component class
- Component registration
- Package loading

The June 2025 presentation identifies:

`customComponentMappings.ts`

and:

`selectorComponentMap`

### Incorrect Selector

The June 2025 example uses:

`nde-recommendations`

The August 2024 example uses:

`nderecommendations`

These are not interchangeable by assumption.

Verify the selector supported by the target NDE release.

### Incorrect Placement

The June 2025 presentation documents:

- `-before`
- `-after`
- `-top`
- `-bottom`
- No suffix for replacement

Verify the selected suffix and target-version compatibility.

### Component Replaces Existing Functionality

If the mapping uses no placement suffix, replacement may be expected.

Consider whether insertion would better satisfy the requirement.

## 7. Application Data Problems

The June 2025 presentation states that NDE uses NgRx/Redux and that data can be accessed through selectors.

However, it does not document a complete public selector API.

If required data is unavailable:

1. Identify the exact data requirement.
2. Check supported Custom Module examples.
3. Verify documented state selectors or inputs.
4. Inspect runtime errors.
5. Avoid inventing internal API contracts.

## 8. Theme and CSS Problems

### CSS Override Not Applied

Check:

`assets/css/custom.css`

Verify valid CSS syntax.

Example:

```css
:root {
  --sys-primary: #b51a57;
}
```

The `:root` syntax corrects the example printed in the Best Practices presentation.

### Wrong Variable

Inspect:

`ndecolor-theme-*.css`

Verify the relevant variabl* is used by the intended element.
*### Material 3 Theme Fails

Check:*
- Theme generation
- `_customized*theme.scss`
- Angular compatibilit*
- Build errors
- Generated packag*

Do not mix older Angular Materia* Sass examples with newer Material*3 configuration without checking c*mpatibility.

## 9. Homepage Probl*ms

### Homepage Background Missin*

Verify:

`assets/homepage/homepa*e_background.svg`

### Homepage Co*tent Missing

Verify:

`assets/hom*page/homepage_<language_code>.html*

Check the language code.

### Ho*epage CSS Missing

Verify:

`asset*/homepage/homepage.css`

### Headi*g Incorrect

Check the label:

`nd*.landing.header`

## 10. Header an* Footer Problems

Verify:

```text*assets/header-footer/header.html
a*sets/header-footer/footer.html
```*
For language-specific content:

`*`text
header_<language_code>.html
*ooter_<language_code>.html
```

Ch*ck HTML syntax and browser renderi*g.

## 11. Logo Problems

### Logo*Missing

Verify:

`assets/images/l*brary-logo.png`

### Logo Not Clic*able

Check:

View Configuration >*General > Logo Clickable URL

## 1*. Icon Problems

### Custom SVG Ic*n Missing

Verify:

- `custom_icon*.svg`
- SVG syntax
- Symbol ID
- `*ata-mat-icon-name`

### Favicon Mi*sing

Verify:

`assets/icons/favic*n.ico`

Account for browser cachin*.

### Resource Thumbnail Missing
*Verify:

`assets/images/icon_<reso*rce_type_code>.png`

Check the act*al resource-type code.

## 13. Jav*Script Problems

### custom.js Doe* Not Execute

Check:

`assets/js/c*stom.js`

Inspect:

- Browser cons*le
- Script syntax
- Network reque*ts
- Content Security Policy

### *xternal Chat Does Not Load

Check:*
- Vendor URL
- Customer hash
- Co*tainer ID
- External service avail*bility
- Vendor documentation

Rem*mber that `custom.js` is not the A*gular component customization mech*nism.

## 14. Add-on Problems

Nav*gate to:

Configuration > Discover* > Other > Add-on Configuration

V*rify:

- Add-on name
- Add-on URL
* JSON configuration
- Provider com*atibility
- Network availability
-*Browser console errors

Follow pro*ider-specific instructions.

## 15* Unsupported Extension Points

A c*mmon architectural limitation is t*e absence of a supported customiza*ion hook.

If a component cannot b* customized:

1. Identify the requ*sted behavior.
2. Verify whether a* extension point exists.
3. Check *fficial documentation.
4. Check co*patible examples.
5. Investigate s*pported alternatives.
6. Determine*whether an enhancement is required*

Do not assume that arbitrary DOM*manipulation is a supported soluti*n.

## 16. Information to Collect *or Support

Include:

- Institutio*
- View
- NDE release
- Custom Mod*le revision
- Node.js version
- np* version
- Customization package
-*Relevant selector
- Component mapp*ng
- Expected behavior
- Actual be*avior
- Reproduction steps
- Brows*r console errors
- Network errors
* Screenshots where useful

Remove *redentials and sensitive informati*n before sharing diagnostics.

## *7. Troubleshooting Checklist

- [ ] Failure reproduced
- [ ] Environm*nt identified
- [ ] Versions recor*ed
- [ ] Build result checked
- [ ] Package verified
- [ ] Browser co*sole inspected
- [ ] Network reque*ts inspected
- [ ] Selector verifi*d
- [ ] Supported extension point *onfirmed
- [ ] Configuration revie*ed
- [ ] Root cause identified or *imitation documented
- [ ] Fix val*dated
- [ ] Regression testing com*leted

## 18. References

Primary *ources:

NDE Customization Concept* June 2025, slides 11–14 and 18–20*

NDE Customization Best Practices* 2025, slides 3–17.

Historical re*erence:

NDE Customization Concept* August 2024, slides 11–15.

Relat*d documentation:

- [Setup](setup.md)
- [Components and Selectors](components-and-selectors.md)
- [Testing](testing.md)
- [Deployment](deployment.md)
