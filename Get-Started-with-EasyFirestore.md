<p align="center">
<img src="https://i.ibb.co/N1Rs1Wz/Social-Banner.png" width=500/>
</p>

# Overview

Welcome to **EasyFirestore**! 🎉

EasyFirestore makes it fast and easy to:
- store, update, and retrieve documents quickly
- format data into documents and models that are ready to use with Firestore
- easily link child documents to a list of document ID's in a parent document
- retrieve a list of child documents given a list of ID's
- query for documents in a Swift-y manner

Benefits of EasyFirestore:
- 📦 Out-of-the-box cacheing saves your Firestore read count
- 🤔 Tackle database problems with ease using EasyFirestore's linking methods
- 📈 Automatically track metrics such as document indexes using the `Singleton` protocol

# Requisites

- [x] [Installation](https://github.com/Flowductive/easy-firebase/wiki/Installation)

# What You'll Learn

In this page, you'll learn about:
1. Setting up Firestore in Firebase Console [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#setting-up-firestore-in-firebase-console)
2. Create a Document Type [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#create-a-document-type)
3. Sending a Document to Firestore [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#sending-a-document-to-firestore)
4. Linking to an Array of Document IDs [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#linking-to-an-array-of-document-ids)
5. Retrieving Data from Firestore [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#retrieving-data-from-firestore)
6. Listening to Data Updates from Firestore [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#listening-to-data-updates-from-firestore)
7. Querying for Documents in Firestore [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#querying-for-documents-in-firestore)
8. The Document Cache [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#the-document-cache)
9. Managing One-Document Storage with Singletons [→](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyFirestore#managing-one-document-storage-with-singletons)

# Get Started

## Setting up Firestore in Firebase Console

To get started, you'll need to set up Firestore in your [Firebase console](https://console.firebase.google.com). Find the **Firestore** tab and click the **Get Started** button.

<img src="https://i.ibb.co/sCq9nBL/Screen-Shot-2022-04-19-at-4-08-46-AM.png" width=200 />

Start in **test mode**, then click **Next**.

<img src="https://i.ibb.co/Rjv5tSW/Screen-Shot-2022-04-19-at-4-10-00-AM.png" width=450 />

Pick a suitable database location, then click **Enable**.

<img src="https://i.ibb.co/qW4f22f/Screen-Shot-2022-04-19-at-4-12-32-AM.png" width=450 />

You're good to go!

## Create a Document Type

You'll first need to create a type that conforms to the `Document` protocol:

```swift
class ExampleDocument: Document {
  
}
```

Every class that conforms to `Document` has two required properties:

| Property Name | Description                               |
|---------------|-------------------------------------------|
| `id`          | The unique identifier of the document.    |
| `dateCreated` | The date the document object was created. |

You'll need to add your own custom properties as well:

```swift
class ExampleDocument: Document {
  
  // These properties are required by the Document protocol.
  var id: String
  var dateCreated: Date
  
  // These properties are custom.
  var foodName: String = ""
  var calories: Int = 0
}
```

## Sending a Document to Firestore

Once you have local instances of your Document, you can easily set your documents in Firestore using:

```swift
myDocument.set()
```

Equivalently, you can use the `EasyFirestore.Storage` helper struct to send the document:

```swift
EasyFirestore.Storage.set(myDocument)
```

Most EasyFirestore methods like `set()` have optional completion handlers, which are called when the operation is complete:

```swift
myDocument.set(completion: { error in
  if let error = error {
    print("An error occured! \(error.localizedDescription)")
  } else {
    // No problems setting the document in Firestore.
  }
})
```

Conversely, the document can easily be deleted:

```swift
EasyFirestore.Removal.remove(myDocument)
```

## Linking to an Array of Document IDs

Every document has an `id`. If you wish to store a list of documents in another document type, it's useful to store a list of document IDs rather than the documents themselves to save on the size of a document. EasyFirestore makes document linking easy with pre-defined methods.

To see this in action, consider a `Dealership` document type with a list of car ID's, `cars`, of document type `Car`:

```swift
class Dealership: Document {
  // DocumentID is equivalent to a String, and is available when you import EasyFirebase.
  var cars: [DocumentID]

  // ...
} 

class Car: Document {
  var make: String
  var model: String
  var year: Int

  // ...
}
```

We create a `Car` object and link it to the dealership:

```swift
let car = new Car(make: "Toyota", model: "Corolla", year: 2017)
car.assign(toField: "cars", using: \.cars, in: dealership)
```

If you wish to link the object *and send it*, you can use `setAssign(...)`:

```swift
car.setAssign(toField: "cars", using: \.cars, in: dealership)
```

Again, the `EasyFirestore.Linking` helper struct can be used to do this.

<details>
<summary>ℹ️ Quick Tip </summary>
EasyFirestore has many helper structs, including Storage, Retrieval, Querying, Updating, Removal, Linking, Cacheing, and Listening.
</details>

## Retrieving Data from Firestore

You can use the `EasyFirestore.Retrieval` helper struct to fetch a document of a given type:

```swift
EasyFirestore.Retrieval.get(id: someDocumentID, ofType: ExampleDocument.self) { document in
  // Check that the document exists...
  guard let document = document else { return }
  // Run code related to the document here.
}
```

If you have a list of document IDs, you can fetch an array of documents of the same type:

```swift
EasyFirestore.Retrieval.get(ids: [docID1, docID2, docID3], ofType: ExampleDocument.self) { documents in
  // If no documents are successfully retrieved, an empty array will be passed.
  allDocs.append(documents)
}
```

Returning to our car/dealership example, we can also retrieve an array of child documents based on the parent document's ID array field:

```swift
EasyFirestore.Retrieval.getChildren(from: \.cars, in: dealership, ofType: Dealership.self, onFetch: { documents in
  // Passes all of the car objects with IDs given by dealership.cars
})
```

## Listening to Data Updates from Firestore

Just as you can retrieve a document from Firestore once, you can also update a document locally whenever the document updates in Firestore.

```swift
EasyFirestore.Listening.listen(to: myDocumentID, ofType: ExampleDocument.self, key: "listenerKeyName", onUpdate: { document in
  // Check the document exists...
  guard let document = document else { return }
  // The updated document is safely available here.
})
```

## Querying for Documents in Firestore

You can match an array of documents of a given type:

```swift
EasyFirestore.Querying.where(\ExampleDocument.name, .equals, "John Appleseed", completion: { documents in
  // The queried documents are passed here.
})
```

There are various ways to match queries, called `Comparison`s:

| Comparison        | Description                                                                                 |
|-------------------|---------------------------------------------------------------------------------------------|
| `.equals`         | The field value in Firestore **equals** the provided parameter                              |
| `.notEquals`      | The field value in Firestore **does not equal** the provided parameter                      |
| `.lessThan`       | The field value in Firestore is **less than** the provided parameter                        |
| `.lessEqualTo`    | The field value in Firestore is **less than or equal to** the provided parameter            |
| `.greaterThan`    | The field value in Firestore is **greater than** the provided parameter                     |
| `.greaterEqualTo` | The field value in Firestore is **greater than or equal to** the provided parameter         |
| `.contains`       | The field value array in Firestore **contains** the provided parameter                      |
| `.containsAnyOf`  | The field value array in Firestore **contains any element of** the provided parameter array |
| `.in`             | The field value in Firestore **is an element of** the provided parameter array              |
| `.notIn`          | The field value in Firestore **is not an element of** the provided parameter array          |

You can order and limit data, as well:

```swift
EasyFirestore.Querying.where(\.ExampleDocument.name, .in, ["Albert", "Ben", "Carey"], order: .ascending, limit: 8, completion: {
  // A maximum of 8 documents, sorted in ascending order by the name field.
})
```

When using the `order` parameter (`.ascending` or `.descending`), the documents are sorted by the provided field.

Additionally, you can chain multiple queries:

```swift
EasyFirestore.Querying.where((\ExampleDocument.age, .greaterThan, 18), (\.name, .lessThan, "L"), completion: { document in
  // ...
})
```

When chaining, be sure to follow the [Firestore Querying Limitations](https://firebase.google.com/docs/firestore/query-data/queries?authuser=0#query_limitations).

## The Document Cache

Sometimes you'll repeatedly access documents, which can spike your read count. To avoid this, EasyFirestore automatically caches documents for future retrieval.

Documents that are retrieved from Firestore are automatically cached. By default, documents fetched using `EasyFirestore.Retrieval.get(...)` rely on the cache to get previously fetched documents. To bypass this, and to always receive up-to-date documents, pass `false` to the `useCache` parameter:

```swift
EasyFirestore.Retrieval.get(id: myDocumentId, ofType: ExampleDocument.self, useCache: false, completion: { document in
  // ...
})
```

You can interact with the cache manual by using the `EasyFirestore.Cacheing` helper struct.

```swift
// Manually store the document in the cache
EasyFirestore.Cacheing.register(myDocument)
// Manually retrieve the document from the cache
EasyFirestore.Cacheing.grab(myDocumentID, fromType: ExampleDocument.self)
```

It is possible to bypass cache usage entirely:

```swift
EasyFirebase.useCache = false
```

## Managing One-Document Storage with Singletons

If you want to store data that is global to all users/devices, use a `Singleton`. Singletons are of type `Document`, but they have a few special properties. First, their `id` is simply a name used to define the singleton.

```swift
class ExampleSingleton: Singleton {
  
  // Required by the Singleton protocol
  var id: SingletonName
  var dateCreated: Date
  
  // Custom, one-time properties
  var totalUsers: Int = 0
  var totalCars: Int = 0
}
```

To store the singleton properly, you **must** use the `EasyFirestore.Storage.set(_:)` method:

```swift
EasyFirestore.Storage.set(mySingleton)
```

Such a singleton will be stored in a collection called `"Singleton"` with a name based on the singleton's `id` value.

# Next Steps

🔑 [Get Started with EasyAuth](https://github.com/Flowductive/easy-firebase/wiki/Get-Started-with-EasyAuth)