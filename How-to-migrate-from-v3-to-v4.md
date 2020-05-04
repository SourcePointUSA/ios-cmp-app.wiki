Luckily our API hasn't changed much since then. A few renaming here and there, a couple of different parameters but, the fundamental workflow is essentially the same.

1. Renamed `ConsentDelegate` to `GDPRConsentDelegate`
2. Renamed `ConsentViewController` to `GDPRConsentViewController`
3. The constructor of `GDPRConsentViewController` no longer throws exception. So you no longer need to `try` when instantiating it.
4. The constructor also has new parameter names (labels).
    1. `property` renamed to `propertyName` and its type changed from `String` to `GDPRPropertyName`. We'll validate the property name to avoid further headaches if the name contains invalid characters.
    2. `campaign` renamed to `campaignEnv` and its type changed from `String` to an enum `GDPRCampaignEnv`.
    3. removed the parameter `showPM: Bool`. You now just need to call `.loadPrivacyManager()`.
5. `onMessageReady` renamed to `gdprConsentUIWillShow`
6. The signature of `onConsentReady` changed from `onConsentReady(controller: ConsentViewController)` to `onConsentReady(gdprUUID: GDPRUUID, userConsent: GDPRUserConsent)`.
   1. Now we return the user consents in that delegate function, you no longer need to make an extra http call in order to get all user consents.
7. `onErrorOccurred` renamed to `onError`
8. Introduced delegate method `consentUIDidDisappear` to signal the user has taken an action and the `GDPRConsentViewController`'s UI is done. You should dismiss the controller here.

You can also check the [complete diff between v3.1.0 and v4.1.4](https://github.com/SourcePointUSA/ios-cmp-app/compare/3.1.0...4.1.4) in which this guide was based on.