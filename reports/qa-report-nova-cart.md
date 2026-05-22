# Manual QA Report: Nova Cart Demo Checkout

## Scope

Target: `demo-app/index.html`

Type: portfolio sample using an original fictional checkout page

Date: 2026-05-22

Test style: manual exploratory QA with desktop and responsive layout checks

Out of scope: security testing, real payments, account access, third-party APIs,
and production traffic

## Environment

- Browser: Chrome desktop
- Desktop viewport: 1440 x 900
- Mobile responsive viewport: 390 x 844
- Network: local file only

## Summary

The desktop checkout layout is readable and the main product information is
visible. The mobile layout has one release-blocking responsive issue in the
coupon area and two medium issues around form validation and navigation clarity.

## Findings

### NC-QA-001: Coupon row causes horizontal overflow on mobile

Severity: High

Environment: Chrome responsive viewport, 390 x 844

Steps to reproduce:

1. Open `demo-app/index.html`.
2. Resize the viewport to approximately 390 px wide.
3. Scroll to the `Coupon` section.
4. Observe the coupon input and `Apply` button row.

Expected behavior:

The coupon input and button should fit inside the visible mobile viewport without
horizontal scrolling.

Actual behavior:

The coupon row keeps a minimum width of 390 px while also sitting inside a
padded container. This creates horizontal overflow on narrow mobile screens.

Evidence:

The responsive CSS sets `.coupon-row` to `min-width: 390px` inside the mobile
media query.

Retest note:

Remove the fixed minimum width or replace it with `width: 100%` and allow the
grid to stack below a smaller breakpoint.

### NC-QA-002: Place order button does not validate empty delivery fields

Severity: Medium

Environment: Chrome desktop and mobile responsive view

Steps to reproduce:

1. Open `demo-app/index.html`.
2. Leave `Full name`, `Email address`, and `Shipping region` empty.
3. Select `Place order`.

Expected behavior:

The page should explain which required fields are missing before allowing the
order flow to continue.

Actual behavior:

The button has no validation state or user feedback. A user cannot tell whether
the click failed, succeeded, or is waiting for another step.

Evidence:

The form fields do not use `required`, there is no validation message container,
and the `Place order` button has `type="button"` with no visible handler.

Retest note:

Add required-field validation and a clear inline message for each empty or
invalid field.

### NC-QA-003: Support link points to a missing page section

Severity: Medium

Environment: Chrome desktop and mobile responsive view

Steps to reproduce:

1. Open `demo-app/index.html`.
2. Select the `Support` link in the header.
3. Observe whether the page moves to a support section.

Expected behavior:

The support link should move to a visible support section or open a working
support route.

Actual behavior:

The link points to `#support`, but no element with `id="support"` exists on the
page.

Evidence:

The header contains `<a href="#support">Support</a>`, and the document does not
define a matching `id`.

Retest note:

Add a support section with the matching anchor or replace the link with a valid
route.

### NC-QA-004: Email field is text-like and does not trigger browser email validation

Severity: Low

Environment: Chrome desktop and mobile responsive view

Steps to reproduce:

1. Open `demo-app/index.html`.
2. Enter `abc` in the email field.
3. Attempt to place the order.

Expected behavior:

The browser should identify invalid email format or the app should show an
inline validation message.

Actual behavior:

The field is missing `type="email"`, so browser-level email validation is not
available.

Evidence:

The email field uses `<input autocomplete="email">` without `type="email"`.

Retest note:

Set `type="email"` and verify invalid values are blocked with a readable message.

## Retest Checklist

- Coupon row fits at 390 px and 360 px widths without horizontal scrolling.
- Empty delivery fields show required-field errors.
- Invalid email format is rejected.
- Support link reaches a visible section or valid route.
- Desktop layout still displays products, form, and order summary correctly.

## Notes

This report is a sample of report structure and writing style. It is not a paid
client deliverable and does not describe a third-party production website.
