# Introduction
We all know that the WebView is a great start... It allows for great customisability and it's easy to change layouts with plain ol' HTML & CSS. However, we also know that it brings a lot of complexity and performance issues to our apps. 

That's why we are introducing the Native Message. It's just out of the oven, so if you find some edge case don't hesitate in contacting us!

# How to
There are two ways in which you can render the consent message natively. You can either do all the work by yourself (don't worry, we have examples) or use the pre-defined `GDPRNativeMessageViewController`. 

## Using `GDPRNativeMessageViewController`
There's still some work to do though, let's have a look:

```swift
/// in your ViewController

import UIKit
import ConsentViewController

class ViewController: UIViewController {
    var messageController: GDPRNativeMessageViewController?
    var activityIndicator = UIActivityIndicatorView(style: .gray)

    lazy var consentViewController: GDPRConsentViewController = { return GDPRConsentViewController(
        accountId: 22,
        propertyId: 2372,
        propertyName: try! GDPRPropertyName("mobile.demo"),
        PMId: "5c0e81b7d74b3c30c6852301",
        campaignEnv: .Public,
        targetingParams: ["native": "true"], // this is only necessary due to our own scenario
        consentDelegate: self
    )}()

    @IBAction func onSettingsTap(_ sender: Any) {
        consentViewController.loadPrivacyManager()
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        consentViewController.loadNativeMessage(forAuthId: nil)
    }
}

extension ViewController: GDPRConsentDelegate {
    /// called when there's a message to show and its content (`GDPRMessage`) is ready
    func consentUIWillShow(message: GDPRMessage) {
        messageController = GDPRNativeMessageViewController(messageContents: message, consentViewController: consentViewController)
        messageController!.modalPresentationStyle = .popover
        present(messageController!, animated: true, completion: nil)
    }

    /// called when the web consent UI is ready (in this case the Privacy Manager)
    func consentUIWillShow() {
        if messageController?.viewIfLoaded?.window != nil {
            messageController?.present(consentViewController, animated: true, completion: nil)
        } else {
            present(consentViewController, animated: true, completion: nil)
        }
    }

    /// called after an action is taken by the user and the consent info is returned by SourcePoint's endpoints
    func onConsentReady(gdprUUID: GDPRUUID, userConsent: GDPRUserConsent) {
        print("onConsentReady: ", gdprUUID, userConsent)
    }

    /// called on every Consent Message / PrivacyManager action. For more info on the different kinds of actions check
    /// `GDPRActionType`
    func onAction(_ action: GDPRAction, consents: PMConsents?) {
        switch action.type {
        case .PMCancel:
            dismissPrivacyManager()
        default:
            consentViewController.reportAction(action, consents: consents)
            dismiss(animated: true, completion: nil)
        }
    }

    private func dismissPrivacyManager() {
        if messageController?.viewIfLoaded?.window != nil {
            messageController?.dismiss(animated: true, completion: nil)
        } else {
            dismiss(animated: true, completion: nil)
        }
    }

    func onError(error: GDPRConsentViewControllerError?) {
        print("ERROR: ", error?.description ?? "<empty>")
    }
}
```
You can see it in action by running the `NativeMessage` example app. 

## Implementing your own NativeMessage layout

Sometimes the layout we provided is not enough for your use case (or you have better designer than I am), in that case you just need to implement something similar to the class `GDPRNativeMessageViewController`, modifying it to your own needs and using it like the example in the section above.
