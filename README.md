// 1. Create database "contact" and collection "contactlist"
// (MongoDB will create them automatically when you insert a document)

// 2. Insert the documents
use contact

db.contactlist.insertMany([
  { last_name: "Ben", first_name: "Moris", email: "ben@gmail.com", age: 26 },
  { last_name: "Kefi", first_name: "Seif", email: "kefi@gmail.com", age: 15 },
  { last_name: "Emilie", first_name: "brouge", email: "emilie.b@gmail.com", age: 40 },
  { last_name: "Alex", first_name: "brown", age: 4 },
  { last_name: "Denzel", first_name: "Washington", age: 3 }
])

// 3. Display all of the contacts list
db.contactlist.find()

// 4. Display all information about only one person using their ID (replace with real _id)
db.contactlist.find({ _id: ObjectId("INSERT_OBJECT_ID_HERE") })

// 5. Display all the contacts with an age > 18
db.contactlist.find({ age: { $gt: 18 } })

// 6. Display all the contacts with age > 18 and first name containing "ah"
db.contactlist.find({
  age: { $gt: 18 },
  first_name: { $regex: "ah", $options: "i" }
})

// 7. Change the contact's first name from "Kefi Seif" to "Kefi Anis"
db.contactlist.updateOne(
  { last_name: "Kefi", first_name: "Seif" },
  { $set: { first_name: "Anis" } }
)

// 8. Delete the contacts that are aged under 5 (Destructive operation!)
db.contactlist.deleteMany({ age: { $lt: 5 } })

// 9. Display all of the contacts list again
db.contactlist.find()
