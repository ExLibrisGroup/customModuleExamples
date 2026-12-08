# NDE JavaScript Customization and Add-ons

## 1. Introduction

Primo NDE supports JavaScript-based integrations and dynamically loaded third-party add-ons.

Two mechanisms must be distinguished:

1. Standalone JavaScript through `assets/js/custom.js`
2. Third-party integrations through Add-On Configuration

Advanced Angular component customization is a separate mechanism.

The correct approach depends on the integration requirements.

## 2. Standalone JavaScript

The 2025 Best Practices presentation documents:

`assets/js/custom.js`

This file can execute JavaScript when the NDE interface loads.

Typical use cases include:

- Loading external service scripts
- Integrating a chat service
- Initializing standalone widgets

### Important Limitation

The presentation explicitly states that this `custom.js` mechanism is not the same as the older customization approach used for Angular component integration.

Do not use it as a substitute for supported Angular extension points.

For component-level customization, use the advanced Custom Module project.

## 3. Example: Springshare Chat Integration

The 2025 Best Practices presentation demonstrates loading a Springshare LibAnswers chat integration.

The following example preserves the documented approach while replacing the demonstration hash with a placeholder.

```javascript
const hash = 'REPLACE_WITH_CUSTOMER_HASH';

const scriptEl = document.createElement('script');

scriptEl.onload = () => {
  console.log('loaded springshare script');
};

scriptEl.src =
  `https://springylib.libanswers.com/load_chat.php?hash=${encodeURIComponent(hash)}`;

const divEl = document.createElement('div');

divEl.id = `libchat_${hash}`;

document.head.appendChild(scriptEl);
document.head.appendChild(divEl);
```

### Source Notes

The original presentation uses a demonstration hash.

The example above replaces it with a placeholder.

The URL formatting has been normalized because the original PDF wraps the hash across lines.

The integration has not been verified against the vendor's current implementation.

### Before Deployment

Verify:

- Customer-specific hash
- Vendor integration instructions
- Required DOM container
- Script loading behavior
- Content Security Policy
- Privacy requirements
- Accessibility
- Browser compatibility

Do not deploy the demonstration hash.

## 4. External Script Considerations

External JavaScript introduces dependencies outside NDE.

These dependencies may affect:

- Performance
- Security
- Privacy
- Availability
- Accessibility
- Compatibility

### Security

Only load scripts from trusted providers.

Review:

- Script origin
- Required permissions
- Content Security Policy
- Data collection
- Third-party dependencies

### Privacy

Determine whether the integration:

- Collects personal information
- Uses cookies
- Tracks users
- Requires consent
- Transfers data to external services

### Performance

External scripts should not unnecessarily delay the discovery interface.

### Failure Handling

An unavailable external service should not prevent users from searching or accessing records.

## 5. Third-Party Add-ons

NDE provides infrastructure for dynamically loading add-ons developed by external stakeholders.

The 2025 Best Practices presentation identifies:

- Vendors
- Consortia
- Community developers

Add-ons are configured through:

Configuration > Discovery > Other > Add-on Configuration

## 6. Add-on Configuration

The presentation describes the following configuration elements:

- Add-on name
- Add-on URL
- JSON configuration

The precise schema depends on the add-on provider.

### Configuration Process

1. Obtain the provider's NDE integration instructions.
2. Confirm compatibility with the target NDE version.
3. Open Add-On Configuration.
4. Enter the required add-on information.
5. Provide the required JSON configuration.
6. Save the configuration.
7. Test the integration.

### Important

The presentation contains a demonstration add-on URL.

That URL is not a production recommendation.

Do not reuse demonstration endpoints or invent JSON configuration properties.

Follow the provider's instructions.

## 7. Add-ons and Module Federation

The Best Practices presentation explains that NDE uses Webpack Module Federation to dynamically load customization functionality.

The architecture supports both:

- Institution customization modules
- Compatible external add-ons

However, the configuration and development workflows are different.

### Institution Custom Module

Developed using:

https://github.com/ExLibrisGroup/customModule

Used for supported Angular component customization.

### Third-Party Add-on

Developed by an external provider.

Configured using Add-On Configuration and provider-specific instructions.

Do not assume that a third-party add-on uses the same component mapping file as an institution customization module.

## 8. Choosing the Correct Mechanism

| Requirement | Recommended Mechanism |
|-------------|-----------------------|
| Load standalone chat script | `assets/js/custom.js` |
| Add a vendor-provided extension | Add-On Configuration |
| Insert a custom Angular component | Advanced customization |
| Replace a supported Angular component | Advanced customization |
| Change colors or branding | Standard branding |
| Modify unsupported internal NDE behavior | Requires investigation |

Use the least invasive supported mechanism.

## 9. Testing JavaScript Integrations

After adding a script:

1. Load the NDE interface.
2. Open browser developer tools.
3. Check the console.
4. Inspect network requests.
5. Verify the script loads.
6. Verify the integration initializes.
7. Test navigation.
8. Test search and record display.
9. Test responsive behavior.
10. Test failure scenarios.

### Common Problems

- Incorrect script URL
- Invalid customer token
- Content Security Policy restrictions
- Missing DOM element
- External service unavailable
- JavaScript runtime errors

## 10. Testing Add-ons

Verify:

- Correct add-on URL
- Correct JSON configuration
- Provider compatibility
- Successful module loading
- Expected functionality
- Browser console errors
- Network failures
- Accessibility
- Security requirements

## 11. Troubleshooting

### Script Does Not Load

Check:

- Script URL
- Network response
- Browser console
- Content Security Policy
- External provider availability

### Chat Widget Does Not Appear

Check:

- Customer hash
- Container ID
- Vendor instructions
- Initialization behavior
- Browser console errors

### Add-on Does Not Load

Check:

- Add-on URL
- Configuration JSON
- Provider requirements
- Target NDE version
- Network and console errors

### Angular Component Does Not Appear

Do not troubleshoot it as a `custom.js` issue.

Verify the advanced customization package and component mapping.

## 12. Best Practices

- Prefer documented integration mechanisms.
- Use trusted providers.
- Review security and privacy.
- Keep external scripts minimal.
- Avoid undocumented DOM manipulation.
- Test external-service failures.
- Record provider versions.
- Retest after upgrades.
- Preserve rollback options.

## 13. References

Primary source:

NDE Customization Best Practices, 2025.

Relevant slides: 3, 6, 15, 17.

Supporting source:

NDE Customization Concept, June 2025.

Relevant slides: 6–7, 11–14.

Related documentation:

- [Architecture](architecture.md)
- [Components and Selectors](components-and-selectors.md)
- [Testing](testing.md)
- [Troubleshooting](troubleshooting.md)
