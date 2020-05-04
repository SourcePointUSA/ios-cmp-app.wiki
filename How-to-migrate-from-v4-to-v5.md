# Before you begin

The main difference between v4 and v5 lies on the version of the Transparency & Consent Framework (TCF) supported. Our v4 supports [TCFv1](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/Mobile%20In-App%20Consent%20APIs%20v1.0%20Final.md#cmp-internal-structure-defined-api-) and our v5 supports [TCFv2](https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/TCFv2/IAB%20Tech%20Lab%20-%20CMP%20API%20v2.md#in-app-details). So, in order to use the v5 SDK your property needs to be setup on our dashboard to support TCFv2.

# Migrating from v3 to v4
If you're not on v4 yet, check our [wiki on how to migrate from v3 to v4](https://github.com/SourcePointUSA/ios-cmp-app/wiki/How-to-migrate-from-v3-to-v4) before you proceed. It's not that hard so you may as well skip it.

# Migrating from v4 to v5
The v5 API has been kept intentionally the same as v4 to make the transition from TCFv1 (v4) to TCFv2 (v5) as easy as possible.

The only additions are the following:

1. `GDPRUserConsent` has now 3 extra attributes:
    1. `specialFeatures: [String]`: an array containing the special features setup in the dashboard.
    2. `legitimateInterestCategories: [String]`: an array containing the ids of the _legitimate interest_ purposes , also setup on our dashboard.
    3. `tcfData: SPGDPRArbitraryJson`: an _Dictionary_-like object containing all TCF information returned by SourcePoint's APIs. Although this attribute is public, it shouldn't be of interest of app developers. In general, IAB vendors will get this information from the _UserDefaults_ themselves. 
2. The delegate method `onAction(_ action: GDPRAction, consents: PMConsents?)` has changed to `onAction(_ action: GDPRAction)`. This is also something that shouldn't affect the majority of app developers unless you are [rendering the consent UI natively](https://github.com/SourcePointUSA/ios-cmp-app/wiki/Rendering-consent-message-natively).