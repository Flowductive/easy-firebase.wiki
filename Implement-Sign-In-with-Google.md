Thanks for choosing EasyFirebase! 🎉 Follow these steps to implement Google Sign-In into your iOS or macOS project.

# Requisites

- [x] [Installation](https://github.com/Flowductive/easy-firebase/wiki/Installation)
- [x] [Get Started with EasyAuth](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyAuth)

# Set Up Your Project

Go to your [Google Cloud Console](https://console.cloud.google.com/), and navigate to **APIs & Services**. Click the **Credentials** tab, then click **Create Credential**. In the drop-down, choose **OAuth Client ID**.

<img src="https://i.ibb.co/THhmFmW/Screen-Shot-2022-04-22-at-6-26-43-AM.png" width="800" />

## Create OAuth Client ID

### iOS

In the **Application Type** drop-down, choose **iOS**. Next, fill in the fields. For **Name**, choose any name relating to Google Sign-In. For **Bundle ID**, use your Xcode project bundle ID. You can leave the remaining fields blank, and click **Create**.

<img src="https://i.ibb.co/XZzBWzq/Screen-Shot-2022-04-22-at-6-32-28-AM.png" width="800" />

You'll then get an important pop-up. ⚠️ **Click Download plist.** This contains your Client ID, which you'll use to sign in with Google.

<img src="https://i.ibb.co/Hpr7hnD/Screen-Shot-2022-04-22-at-6-34-56-AM.png" width="500" />

### macOS

In the **Application Type** drop-down, choose **Desktop**. Next, fill in the **Name** field with any name relating to Google Sign-In. Then click **Create**.

<img src="https://i.ibb.co/DQ7d22t/Screen-Shot-2022-04-22-at-6-39-40-AM.png" width="800" />

You'll then get an important pop-up. ⚠️ **Click Download plist.** This contains your Client ID and Client Secret, which you'll use to sign in with Google.

<img src="https://i.ibb.co/4MPvVWm/Screen-Shot-2022-04-22-at-6-39-55-AM.png" width="500" />

## Add Google Sign-In to Firebase Auth

Go to your [Firebase Console](https://console.firebase.google.com/). Select the **Authentication** tab, then **Sign-in Method**. Click **Add new provider**, then choose **Google**.

<img src="https://i.ibb.co/xXY2ZpL/Screen-Shot-2022-04-22-at-3-51-10-PM.png" width="800" />

Toggle the **Enable** switch, then fill out the appropriate fields. Finally, click **Save**.

<img src="https://i.ibb.co/w6Zqfft/Screen-Shot-2022-04-22-at-3-54-10-PM.png" width="800" />

## Implement Google Sign-In in Your Project

### iOS

Copy your Client ID that you saved from earlier. Remove `.apps.googleusercontent.com` from the end:

```
Before: xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com
After:  xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

In your view, create a Google Sign-In button, that, when pressed, executes the following:

```swift
EasyAuth.signInWithGoogle(clientID: "xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx") { error in
  // If error is not-nil, an issue occurred.
}
```

### macOS

Copy your Client ID and Secret that you saved from earlier. Remove `.apps.googleusercontent.com` from the end of the Client ID:

```
Client ID Before: xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com
Client ID After:  xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Client Secret: GOCSPX-xxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

In your view, create a Google Sign-In button, that, when pressed, executes the following:

```swift
EasyAuth.signInWithGoogle(clientID: "xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
                          secret: "GOCSPX-xxxxxxxxxxxxxxxxxxxxxxxxxxxx") { error in
  // If error is not-nil, an issue occurred.
}
```