Thanks for choosing EasyFirebase! 🎉 Follow these steps to set up the EasyFirebase example project.

# Setup the Example App

## Install Xcode

You'll need to use a version of Xcode that supports iOS 15.0+.

## Clone and Open the Project

Head to the [repository homepage](https://github.com/Flowductive/easy-firebase), then clone the project.

<img src="https://i.ibb.co/J7dgYxg/Screen-Shot-2022-04-19-at-2-28-03-PM.png" width="400" />

Navigate to the root directory of the project, then find **easy-firebase > Examples > [EasyFirebaseExample_iOS.xcodeproj](https://github.com/Flowductive/easy-firebase/tree/main/Examples/EasyFirebaseExample_iOS.xcodeproj)** and open the Xcode project file.

## Run the Example App

Wait for the dependencies to download, then run the project in a simulator or physical device using <kbd>⌘</kbd><kbd>R</kbd>.

# Using the Example App

## Auth

You can test out the features of EasyAuth. Enter a username or password, create an account or sign in, and then view your user data.

<img src="https://i.ibb.co/c3T0bXS/Screen-Shot-2022-04-19-at-2-33-27-PM.png" width="400" />

## Firestore

This page helps you understand how EasyFirestore works. The local `ExampleDocument` object has three fields: `favFood`, `hasJob` and `age`. You can adjust the local values using the fields and the **Locally Update Object** button. To push to Firestore, use the other buttons. EasyFirestore will automatically update the local object when data in Firestore updates, but you can also use the **Manually Fetch Data** button to do the same.

<img src="https://i.ibb.co/cvMmQRY/Screen-Shot-2022-04-19-at-2-37-38-PM.png" width="400" />

For more details on what each of the buttons do, be sure to browse through the code. Relevant files to check out:

- [AuthView.swift](https://github.com/Flowductive/easy-firebase/blob/main/Examples/EasyFirebaseExample_iOS/AuthView.swift) 🔑
- [ExampleUser.swift](https://github.com/Flowductive/easy-firebase/blob/main/Examples/EasyFirebaseExample_iOS/ExampleUser.swift) 🔑
- [Global.swift](https://github.com/Flowductive/easy-firebase/blob/main/Examples/EasyFirebaseExample_iOS/Global.swift) 🔑🔥
- [FirestoreView.swift](https://github.com/Flowductive/easy-firebase/blob/main/Examples/EasyFirebaseExample_iOS/FirestoreView.swift) 🔥
- [ExampleDocument.swift](https://github.com/Flowductive/easy-firebase/blob/main/Examples/EasyFirebaseExample_iOS/ExampleDocument.swift) 🔥 

> 🔑 = EasyAuth example
> 🔥 = EasyFirestore example