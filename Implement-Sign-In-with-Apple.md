Thanks for choosing EasyFirebase! 🎉 Follow these steps to implement Apple Sign-In into your iOS or macOS project.

# Requisites

- [x] [Installation](https://github.com/Flowductive/easy-firebase/wiki/Installation)
- [x] [Get Started with EasyAuth](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyAuth)

# Set Up Your Project

⚠️ Before you begin, make sure to have an active enrollment in the [Apple Developer Program](https://developer.apple.com/programs/).

## Configure Sign in With Apple

Enable Sign In with Apple for your app on the [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources) page of Apple's developer site.

If you use any of Firebase Authentication's features that send emails to users, including email link sign-in, email address verification, account change revocation, and others, [configure the Apple private email relay service](https://help.apple.com/developer-account/#/devf822fb8fc) and register `noreply@YOUR_FIREBASE_PROJECT_ID.firebaseapp.com` (or your customized email template domain) so Apple can relay emails sent by Firebase Authentication to anonymized Apple email addresses.

## Add Apple Sign-In to Firebase Auth

Go to your [Firebase Console](https://console.firebase.google.com/). Select the Authentication tab, then Sign-in Method. Click Add new provider, then choose Apple.

<img src="https://i.ibb.co/9gKSWb6/a.png" width="800" />

If you need to, copy the authorization callback URL. Then click **Save**.

<img src="https://i.ibb.co/zJJD9gc/b.png" width="800" />

## Implement Apple Sign-In in Your Project

Open your **Project**, then navigate to **Signing + Capabilities**. Choose your app's target, then click the **+** button to add the **Sign in with Apple** capability.

<img src="https://i.ibb.co/VvB3wRz/Screen-Shot-2022-04-22-at-4-44-08-PM.png" width="700" />

⚠️ You'll need to call `signInWithApple()` from an Apple-provided **Sign In with Apple** button. For more information on how to add this into your iOS/macOS project, see [this developer article](https://developer.apple.com/documentation/authenticationservices/implementing_user_authentication_with_sign_in_with_apple).

You can then sign in with Apple easily using `EasyAuth`'s static method:

```swift
EasyAuth.signInWithApple()
```

