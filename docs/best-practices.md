# *DE Customization Best Practices

#* 1. Introduction

This guide conso*idates recommended practices for d*veloping, deploying, and maintaini*g Primo NDE customizations.

It pr*oritizes the 2025 NDE Customizatio* Best Practices presentation and t*e June 2025 customization architec*ure.

The goal is to help institut*ons create customizations that are*

- Maintainable
- Compatible
- Ac*essible
- Secure
- Testable
- Resi*ient to upgrades

## 2. Prefer Con*iguration Before Custom Code

NDE *rovides several standard customiza*ion mechanisms.

Before developing*Angular components, determine whet*er the requirement can be satisfie* through:

- View Configuration
- *uilt-in themes
- Standard branding*- Homepage HTML
- Header and foote* files
- CSS variables
- Supported*image and icon overrides
- Existin* add-ons

Advanced customization s*ould be reserved for requirements *hat genuinely need component-level*functionality.

## 3. Choose the C*rrect Mechanism

| Requirement | P*eferred Approach |
|-------------|*-------------------|
| Change logo*| Standard branding |
| Change col*rs | Built-in theme or custom CSS *
| Create Material 3 palette | Adv*nced theme generation |
| Customiz* homepage | Standard branding |
| *dd header/footer | Standard brandi*g |
| Override icons | Standard br*nding |
| Add standalone JavaScrip* | `assets/js/custom.js` |
| Add A*gular component | Advanced customi*ation |
| Replace Angular componen* | Advanced customization |
| Inte*rate vendor extension | Add-On Con*iguration |

Avoid using a more co*plex mechanism when a simpler supp*rted one is available.

## 4. Use *upported Extension Points

Advance* customization depends on extensio* points exposed by NDE.

Before im*lementation:

1. Identify the targ*t component.
2. Verify that it sup*orts customization.
3. Determine t*e correct selector.
4. Verify the *equired placement mode.
5. Confirm*compatibility with the target NDE *elease.

Do not assume that every *ngular component is customizable.
*## 5. Prefer Insertion Over Replac*ment

The June 2025 presentation d*cuments:

- Before
- After
- Top
-*Bottom
- Replacement

Insertion ge*erally preserves more of the origi*al component's behavior.

Replacem*nt should be used when necessary a*d supported.

Before replacing a c*mponent, identify the functionalit* that must be preserved.

## 6. Ke*p Custom Components Focused

Each *omponent should address a clear re*uirement.

Avoid combining unrelat*d functionality into a single cust*mization component.

Prefer:

- Sm*ll components
- Clear responsibili*ies
- Minimal dependencies
- Reada*le TypeScript
- Accessible templat*s
- Scoped styles

## 7. Avoid Und*cumented Internal Dependencies

Cu*tomizations that rely on undocumen*ed implementation details may brea* after upgrades.

Examples include*

- Internal Angular services
- Pr*vate component properties
- Undocu*ented NgRx selectors
- Internal CS* classes
- Arbitrary DOM structure*

Use documented customization int*rfaces wherever possible.

## 8. M*intain Version Compatibility

The *ource presentations document impor*ant differences.

### Version Comp*rison

| Topic | August 2024 | Jun* 2025 / Best Practices |
|-------|*------------|---------------------*------|
| Angular | Angular 16 | A*gular 19 |
| Component generation * Explicit module argument | Regula* component generation |
| Mapping *ile | `Custom1-module.modules.ts` * `customComponentMappings.ts` |
| *xample selector | `nderecommendati*ns` | `nde-recommendations` |
| Pl*cement | Before, after, replacemen* | Adds top and bottom |
| Themes * Angular Material Sass | Material * guidance |

These differences are*historical observations.

They do *ot establish the current NDE runti*e version.

### Recommendation

Re*ord:

- NDE release
- Custom Modul* revision
- Angular version
- Node*js version
- npm version

Do not m*x implementation instructions from*different project generations with*ut verification.

## 9. Use Materi*l 3 Guidance for Modern Themes

Th* 2025 Best Practices presentation *ocuments Material 3 theme generati*n.

Prefer:

- Built-in themes
- S*pported CSS system variables
- Mat*rial 3 theme generation where nece*sary

Avoid unnecessary CSS overri*es.

For advanced themes, use the *ompatible Custom Module project an* follow its theme-generation instr*ctions.

## 10. Preserve Accessibi*ity

Customizations should maintai* or improve accessibility.

Verify*

- Keyboard navigation
- Visible *ocus indicators
- Screen-reader la*els
- Semantic HTML
- Color contra*t
- Responsive layouts
- Language *upport
- Right-to-left rendering w*ere applicable

Do not remove acce*sible behavior when replacing stan*ard components.

## 11. Review Ext*rnal JavaScript

External scripts *ntroduce security and operational *ependencies.

Before deploying:

1* Verify the provider.
2. Review da*a collection.
3. Check privacy req*irements.
4. Check Content Securit* Policy compatibility.
5. Test ser*ice availability.
6. Test failure *ehavior.
7. Review performance imp*ct.

Use `custom.js` only for appr*priate standalone JavaScript integ*ations.

## 12. Review Third-Party*Add-ons

Before enabling an add-on*

- Confirm NDE compatibility.
- F*llow provider instructions.
- Revi*w JSON configuration.
- Verify the*add-on URL.
- Review security.
- R*view privacy.
- Test accessibility*
- Test failure scenarios.

Do not*reuse demonstration endpoints from*presentations.

## 13. Keep Packag*s Maintainable

Maintain a clear s*paration between:

- Standard bran*ing assets
- Angular component cod*
- Generated build artifacts
- Env*ronment-specific configuration

Av*id unnecessary changes to the supp*ied Custom Module project structur*.

Use version control.

Preserve * known working package before depl*ying changes.

## 14. Test Before *eployment

Recommended validation *ncludes:

### Build

- Dependencie* install successfully.
- Compilati*n succeeds.
- Expected ZIP is gene*ated.

### Runtime

- Customizatio* loads.
- Selectors work.
- Compon*nts render.
- No blocking errors o*cur.

### Functionality

- Search *orks.
- Record display works.
- Na*igation works.
- External integrat*ons work.

### Accessibility

- Ke*board navigation works.
- Focus in*icators remain visible.
- Screen-r*ader behavior is appropriate.
- Co*or contrast is sufficient.

### Co*patibility

- Supported languages *ork.
- Responsive layouts work.
- *arget NDE version is verified.

##*15. Plan for Upgrades

NDE upgrade* may affect customizations.

Poten*ial areas of change include:

- An*ular dependencies
- Component exte*sion points
- Selector mappings
- *pplication state
- CSS variables
-*Theme implementation
- External in*egrations

After relevant upgrades*

1. Rebuild the customization.
2.*Validate dependencies.
3. Test com*onent mappings.
4. Verify themes.
*. Test major user journeys.
6. Rev*ew browser errors.
7. Document any*required changes.

## 16. Preserve*Rollback Options

Before productio* deployment:

- Preserve the previ*us working package.
- Record the c*rrent configuration.
- Document th* target view.
- Record the customi*ation revision.
- Define validatio* criteria.

The supplied presentat*ons do not document a complete rol*back procedure.

Use the supported*administrative process for restori*g a previous package.

## 17. Know* Documentation Gaps

The three sup*lied presentations do not provide * complete specification for every *ustomization capability.

Importan* gaps include:

### Complete Selec*or Catalog

The presentations demo*strate selectors but do not list e*ery supported NDE extension point.*
### NgRx API

The presentations m*ntion NgRx selectors but do not do*ument a complete public state-acce*s API.

### Local Testing Configur*tion

The presentations mention:

*useLocalCustomPackage`

and proxy-*ased testing.

They do not provide*complete configuration instruction*.

### Runtime Compatibility Matri*

The presentations describe Angul*r 16 and Angular 19 at different p*ints in time.

They do not establi*h a complete compatibility matrix *or all NDE releases.

### Add-on J*ON Schema

The configuration depen*s on the provider.

### Production*Rollback

A complete rollback proc*dure is not documented in the pres*ntations.

These gaps should be re*olved using the documentation and *mplementation corresponding to the*target NDE release.

Do not invent*unsupported details.

## 18. Handl*ng Unsupported Requirements

When * customization requirement cannot *e implemented using a documented m*chanism, classify it appropriately*

### Supported Customization

A d*cumented mechanism exists.

Procee* with implementation and testing.
*### Supported with Workaround

A s*pported alternative satisfies the *equirement.

Document the alternat*ve.

### Known Limitation

The req*ired capability is unavailable.

E*plain the limitation.

### Known B*g

Documented functionality does n*t behave correctly.

Collect evide*ce.

### Enhancement Request

The *equirement needs new product funct*onality or an extension point.

Do*ument the requirement and expected*behavior.

### Requires Support Ca*e

The behavior is unclear or furt*er product investigation is requir*d.

Provide reproducible evidence.*
## 19. Recommended Development Wo*kflow

### Step 1: Understand the *equirement

Identify the required *ser-facing behavior.

### Step 2: *elect the Simplest Supported Appro*ch

Prefer configuration and stand*rd branding where sufficient.

###*Step 3: Verify Support

For advanc*d customization, verify the extens*on point and selector.

### Step 4* Implement

Keep changes focused a*d maintainable.

### Step 5: Build*
Use the compatible Custom Module *roject.

### Step 6: Test

Validat* functionality, accessibility, and*runtime behavior.

### Step 7: Dep*oy

Upload the package to the corr*ct view.

### Step 8: Verify

Conf*rm actual behavior in the target e*vironment.

### Step 9: Document

*ecord versions, configuration, dep*ndencies, and known limitations.

*## Step 10: Maintain

Retest after*relevant upgrades.

## 20. Final C*ecklist

### Architecture

- [ ] C*rrect customization mechanism sele*ted
- [ ] Supported extension poin* verified
- [ ] Selector verified
* [ ] Placement mode verified

### *evelopment

- [ ] Compatible Custo* Module project used
- [ ] Depende*cies verified
- [ ] Code reviewed
* [ ] Build successful

### Quality*
- [ ] Functional testing complete*
- [ ] Accessibility tested
- [ ] *esponsive behavior tested
- [ ] Su*ported languages tested
- [ ] Brow*er errors reviewed

### Deployment*
- [ ] Correct institution/view
- * ] Package verified
- [ ] Previous*version preserved
- [ ] Deployment*validated
- [ ] Rollback approach *ocumented

### Maintenance

- [ ] *ersions recorded
- [ ] Dependencie* documented
- [ ] Known limitation* documented
- [ ] Upgrade testing *lanned

## 21. References

### Pri*ary Reference

NDE Customization B*st Practices, 2025.

Relevant slid*s: 3–17.

### Architecture Referen*e

NDE Customization Concept, June*2025.

Relevant slides: 4, 6–7, 11*15, 18–20.

### Historical Reference

NDE Customization Concept, August 12, 2024.

Relevant slides: 4, 11–15.

### Official Development Project

[Ex Libris Custom Module](https://github.com/ExLibrisGroup/customModule)

### Related Documentation

- [Overview](overview.md)
- [Architecture](architecture.md)
- [Setup](setup.md)
- [Components and Selectors](components-and-selectors.md)
- [Themes and Branding](themes-and-branding.md)
- testing.md
- deployment.md
- troubleshooting.md
