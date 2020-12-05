# 🍃 MongoDB (NoSQL Database)
This is one of the ways to store data on the backend on node.js app.

## Characteristics of NoSQL database
- `Collections` (table replacements) have no relations, instead parts of data that is needed is duplicated
- Structure does not have to be same for all unlike SQL (**_schemaless_**)
- As there is no need to fetch multiple relational, can be faster than SQL
- Horizontal scaling possible, easier to scale than SQL
- Great performance for mass read/write requests
- one of the most common NoSQL databases is [MongoDB](https://www.mongodb.com/cloud/atlas/lp/try2) that uses fast BSON data format on the background (converted from js obj automatically)

## Using MongoDB

### Option 1: Use pure mongoDB

app.js

```
const mongoConnect = require("./util/database");
...
mongoConnect(() => {
  app.listen(3000);
});

```

utils/database.js

```
     MongoClient.connect("mongodb+srv://zuzze:<password>@cluster0.atyng.mongodb.net/<dbname>?retryWrites=true&w=majority",
    { useUnifiedTopology: true }
  )
    .then(res => {
      console.log("connected!");
      _db = client.db();
      callback();
    })
    .catch(err => {
      console.log(err);
      throw err;
    });
};

// as database is needed in multiple files, it is a a good idea to export it just once here
const getDb = () => {
  if (_db) {
    return _db;
  }
  throw "No database found!";
};

exports.mongoConnect = mongoConnect;
exports.getDb = getDb;
```

#### MongoDB operations

- Create one: `db.collection("products").insertOne({...})`
- Create many: `db.collection("products").insertMany([...])`
- Read one: `db.collection("products").find({_id: new mongodb.ObjectId(prodId) }).next()` or `db.collection("users").findOne({ _id: new ObjectId(userId) })`
- Read all: `db.collection("products").find().toArray()`
- Update one: `db.collection("products").updateOne({ _id: this._id }, { $set: this });`
- Delete one: `db.collection("products").deleteOne({ _id: new mongodb.ObjectId(prodId)})`

### Option 2: Use MongoDB with Mongoose

Mongoose is Object-Document Mapping (ODM) library for MongoDB, similar what Sequelize is for MySQL. It simplifies the mongoDB syntax.

```
npm install --save mongoose
```

#### Connection to Database with mongoose

no need for database.js anymore, just add this into `app.js`

```
const mongoose = require('mongoose')
```

#### Mongoose operations

- Create:

```
const product = new Product({
    title,
    price,
    description,
    imageUrl,
    userId: req.user
  });
product.save()
```
- Read one: `Product.findById(id)`
- Read all: `Product.find()`
- Delete one: `Product.findByIdAndRemove(prodId)`
- Fill in all user object data based on id (mixing collections): `Product.find().populate('userId')`
- Select only certain fields (title, price) / exclude certain fields (\_id) `Product.find().select('title price -_id')`
- Relations in mongoose: `req.user.populate("cart.items.productId").execPopulate()`