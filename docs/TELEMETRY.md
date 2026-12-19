# Telemetry Spec — Required Events

Track these events to have a complete picture of your paywall funnel.
Without them, you can't run meaningful A/B tests or diagnose conversion drops.

---

## Event Schema

### `paywall_viewed`
Fired when the paywall becomes visible to the user.

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"default"`, `"annual_promo"` |
| `placement` | string | `"post_onboarding"`, `"feature_gate"`, `"settings"` |
| `trigger` | string | `"auto"`, `"user_tapped"`, `"feature_locked"` |
| `session_count` | int | `1` |
| `is_returning_user` | bool | `false` |
| `platform` | string | `"ios"`, `"android"`, `"web"` |

---

### `paywall_package_selected`
Fired when the user taps a plan option.

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |
| `package_id` | string | `"$rc_annual"` |
| `package_type` | string | `"annual"`, `"monthly"` |
| `price` | decimal | `49.99` |
| `currency` | string | `"USD"` |
| `has_trial` | bool | `true` |
| `trial_days` | int | `7` |

---

### `paywall_cta_tapped`
Fired when the user taps the subscribe/trial CTA button.

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |
| `package_id` | string | `"$rc_annual"` |
| `cta_label` | string | `"Start Free Trial"`, `"Subscribe"` |

---

### `purchase_started`
Fired immediately before calling `Purchases.purchasePackage()`.

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |
| `package_id` | string | `"$rc_annual"` |

---

### `purchase_succeeded`
Fired after a successful purchase and entitlement verification.

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |
| `package_id` | string | `"$rc_annual"` |
| `is_trial` | bool | `true` |
| `price` | decimal | `0.00` (if trial) |
| `revenue_usd` | decimal | `0.00` (if trial, else price) |
| `entitlement_active` | bool | `true` |

---

### `purchase_cancelled`
Fired when the user dismisses the App Store / Play Store payment sheet.
**This is not an error.** Track it to measure paywall-to-intent drop-off.

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |
| `package_id` | string | `"$rc_annual"` |

---

### `purchase_failed`
Fired on a hard purchase error (network, store unavailable, etc.).

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |
| `error_code` | string | `"network_error"` |
| `error_message` | string | `"No connection..."` |

---

### `restore_tapped`
Fired when the user taps "Restore Purchase."

| Property | Type | Example |
|---|---|---|
| `offering_id` | string | `"annual_promo"` |

---

### `restore_succeeded` / `restore_failed`
Fired after restore completes.

| Property | Type | Example |
|---|---|---|
| `entitlement_active` | bool | `true` |
| `error_message` | string | (on failure only) |

---

## The Funnel

```
paywall_viewed
  └─ paywall_package_selected
       └─ paywall_cta_tapped
            └─ purchase_started
                 ├─ purchase_succeeded  ← conversion
                 ├─ purchase_cancelled  ← drop-off
                 └─ purchase_failed     ← friction
```

**Conversion rate** = `purchase_succeeded` / `paywall_viewed`  
**Intent rate** = `paywall_cta_tapped` / `paywall_viewed`  
**Close rate** = `purchase_succeeded` / `paywall_cta_tapped`

If intent rate is high but close rate is low → pricing or payment friction.  
If intent rate is low → paywall messaging or timing problem.

---

### When does a conversion become a paying subscriber?

A successful purchase can start a free trial. Count it in the paywall funnel above. To measure paid acquisition, follow the same install cohort through its trial window and count unique customers with a first successful charge. Reconcile trial conversions against billing records, since a charge can happen while the app is closed. Exclude restores and renewals from first charges.

For example, take 1,000 new installs with 400 unique paywall viewers. Suppose 80 people start a trial, 32 of those make a first payment, and 8 others buy immediately. With one view and one purchase event per person, all within a fixed observation window:

- Paywall success rate is (80 + 8) / 400 = 22%.
- Trial-to-paid conversion is 32 / 80 = 40%.
- Install-to-paid conversion is (32 + 8) / 1,000 = 4%.

At $800 acquisition spend for those installs, cost per new payer is $800 / 40 = $20. Keep immature trial cohorts separate until their observation window closes.

## Wiring It In

Replace the `print` stubs in `ConversionTracker` with your analytics provider:

```dart
// Mixpanel
Mixpanel.track('paywall_viewed', properties);

// Amplitude
Amplitude.getInstance().logEvent('paywall_viewed', eventProperties: properties);

// PostHog
Posthog().capture(eventName: 'paywall_viewed', properties: properties);

// Segment
Analytics.track('paywall_viewed', properties: properties);
```

Keep event names consistent across platforms. Your experiment analysis depends on it.
