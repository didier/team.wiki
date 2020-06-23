MongoDB is a NoSQL database consisting of documents. This document architecture works much like JavaScript Object Notation (JSON), in the sense that everything is an object, nested in another object.

Say I have a user in my database. That will look like this:

```json
  "_id": {
    "$oid": "5ee252b039426f1c9ae0ae0f"
    },
    "email": "test@test.com",
    "firstName": "Joris",
    "lastName": "User",
    "age": "22",
    "gender": "m",
    "pass": "$2b$10$anFvirkGOj0Kr4JmnqSK7utK7QUJTMi7W2gHNap/9icsbUtO7mPFe",
    "liked": ["5ee25d2fbb19421ed9cdf279"],
    "disliked": [],
    "filter": {
        "orientation": "f",
        "maxAge": 27
    },
    "bio": "Hey! I like skateboarding and going out to eat. In my free time, I play guitar.",
    "interest": ["Football", "Music", "Food"]
``