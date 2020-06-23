MongoDB is a NoSQL database consisting of documents. This document architecture works much like JavaScript Object Notation (JSON), in the sense that everything is an object, nested in another object.

Say I have a user in my database. That will look like this:

```json
{
  "_id": {
    "$oid": "5ee252b039426f1c9ae0ae0f"
  },
  "email": "test@test.com",
  "firstName": "Joris",
  "lastName": "User",
  "age": "22",
  "gender": "m",
  "pass": "$2b$10$anFvirkGOj0Kr4JmnqSK7utK7QUJTMi7W2gHNap/9icsbUtO7mPFe", // encrypted hash
  "liked": ["5ee25d2fbb19421ed9cdf279"],
  "disliked": [],
  "filter": {
    "orientation": "f",
    "maxAge": 27
  },
  "bio": "Hey! I like skateboarding and going out to eat. In my free time, I play guitar.",
  "interest": ["Football", "Music", "Food"]
}
```

As you can see, this user document consist of nested objects. These exist only within this document, in this collection of the database.
A collection within MongoDB is essentially an array of documents, or a folder, if you prefer that analogy.

## The problem

The problem with this folder-like structure as compared to a regular SQL database, is that documents share no relation to other documents. For example, I can't query the name of the users in this user's `liked` array, because they share no relation.

## The solution

In my server-side code, I've made two kinds of relations between different documents in different collections.

### Example A: Users I have liked.

When you like a user, a reference to their unique `ObjectID` is stores in an array. This object ID mirrors a user ID in the app.

When I want to get information on a specific user I've liked, I can simply query their ObjectID, as referenced in my `liked` array. This will in turn give me back their document, with every bit of data they have stored.
