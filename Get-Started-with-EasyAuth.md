# Overview

Welcome to **EasyAuth**! 🎉

EasyAuth makes it fast and easy to:
- create user objects with pre-defined properties,
- manage user details, including email, password, profile images, and *unique* usernames,
- listen to user data updates from Firestore,
- and sign in with third-party providers like Apple and Google.

# Requisites

- [x] [Installation](https://github.com/Flowductive/easy-firebase/wiki/Installation)

# What You'll Learn

In this page, you'll learn about:
1. TODO

# Get Started
## Setting Up your User Class

In your project structure, create a new file for your User class. Import `EasyFirebase`. Then, declare your class. Ensure that your user class extends the `EasyUser` open class.

**ExampleUser.swift**
```swift
import EasyFirebase

class ExampleUser: EasyUser {
  
}
```

## Pre-Defined User Properties

The `EasyUser` open class has several pre-defined properties. These properties should save you time from having to implement your own sign-in system. For a complete list of user properties, see this wiki article. In this article, we'll only focusing on using a few of these properties:

