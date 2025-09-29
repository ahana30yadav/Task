# Task[MongoDB Github.txt](https://github.com/user-attachments/files/22595491/MongoDB.Github.txt)
MongoDB shell version v4.2.0
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("d7f5d2bc-2351-423f-b5ec-08ab84a0c7c6") }
MongoDB server version: 4.2.0
Server has startup warnings:
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten]
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten]
---
Enable MongoDB's free cloud-based monitoring service, which will then receive and display
metrics about your deployment (disk utilization, CPU, operation statistics, etc).

The monitoring data will be available on a MongoDB website with a unique URL accessible to you
and anyone you share the URL with. MongoDB may use this information to make product
improvements and to suggest MongoDB products and deployment options to you.

To enable free monitoring, run the following command: db.enableFreeMonitoring()
To permanently disable this reminder, run the following command: db.disableFreeMonitoring()
---

> show collections
> use myDatabase
switched to db myDatabase
> show collections
foodItem
restaurant
restaurants
> db.restaurants.find().pretty()
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2d"),
        "name" : "Delicious Bites",
        "year" : 2010,
        "location" : "Connaught Place",
        "contact" : "9876543210",
        "email" : "contact@deliciousbites.com",
        "nos_of_days_open" : 365,
        "city" : "Delhi",
        "category" : "meals",
        "serving" : "Dining"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2e"),
        "name" : "Juice Corner",
        "year" : 2015,
        "location" : "Bandra West",
        "contact" : "9123456780",
        "email" : "info@juicecorner.com",
        "nos_of_days_open" : 300,
        "city" : "Mumbai",
        "category" : "juices",
        "serving" : "Takeaway"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2f"),
        "name" : "Snack Shack",
        "year" : 2018,
        "location" : "MG Road",
        "contact" : "9988776655",
        "email" : "snackshack@gmail.com",
        "nos_of_days_open" : 200,
        "city" : "Bangalore",
        "category" : "snack",
        "serving" : "Buffet"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f30"),
        "name" : "City Meals",
        "year" : 2012,
        "location" : "Saket",
        "contact" : "9871234567",
        "email" : "citymeals@food.com",
        "nos_of_days_open" : 350,
        "city" : "Delhi",
        "category" : "meals",
        "serving" : "Dining"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f31"),
        "name" : "Mumbai Diner",
        "year" : 2014,
        "location" : "Andheri East",
        "contact" : "9123987654",
        "email" : "mumbaidiner@gmail.com",
        "nos_of_days_open" : 360,
        "city" : "Mumbai",
        "category" : "meals",
        "serving" : "Dining"
}
>

======================================================================================================

> use myDatabase

switched to db myDatabase
> db.foodItem.insertMany([

...   { name: "Potato Chips", calories: 150, brand: "Haldiram", category: "snack", price: 30 },

...   { name: "Orange Juice", calories: 80, brand: "BTW", category: "juices", price: 50 },

...   { name: "Veg Meal", calories: 400, brand: "Haldiram", category: "meals", price: 120 }

... ])

{

        "acknowledged" : true,

        "insertedIds" : [

                ObjectId("68da275836cd0eb3e2337c01"),

                ObjectId("68da275836cd0eb3e2337c02"),

                ObjectId("68da275836cd0eb3e2337c03")

        ]

}
>
> db.foodItem.insertOne({ name: "Mango Juice", calories: 90, brand: "Tropicana", category: "juices", price: 60 })

{

        "acknowledged" : true,

        "insertedId" : ObjectId("68da276836cd0eb3e2337c04")

}
>
> db.foodItem.insertOne({ name: "Namkeen Mix", calories: 200, brand: "Haldiram", category: "snack", price: 40 })

{

        "acknowledged" : true,

        "insertedId" : ObjectId("68da276836cd0eb3e2337c05")

}
> db.restaurant.insertMany([

...   {

...     name: "Delicious Bites",

...     year: 2010,

...     location: "Connaught Place",

...     contact: "9876543210",

...     email: "contact@deliciousbites.com",

...     nos_of_days_open: 365,

...     city: "Delhi",

...     category: "meals",

...     serving: "Dining"

...   },

...   {

...     name: "Juice Corner",

...     year: 2015,

...     location: "Bandra West",

...     contact: "9123456780",

...     email: "info@juicecorner.com",

...     nos_of_days_open: 300,

...     city: "Mumbai",

...     category: "juices",

...     serving: "Takeaway"

...   },

...   {

...     name: "Snack Shack",

...     year: 2018,

...     location: "MG Road",

...     contact: "9988776655",

...     email: "snackshack@gmail.com",

...     nos_of_days_open: 200,

...     city: "Bangalore",

...     category: "snack",

...     serving: "Buffet"

...   }

... ])

{

        "acknowledged" : true,

        "insertedIds" : [

                ObjectId("68da277636cd0eb3e2337c06"),

                ObjectId("68da277636cd0eb3e2337c07"),

                ObjectId("68da277636cd0eb3e2337c08")

        ]

}
> db.restaurant.insertOne({

...   name: "City Meals",

...   year: 2012,

...   location: "Saket",

...   contact: "9871234567",

...   email: "citymeals@food.com",

...   nos_of_days_open: 350,

...   city: "Delhi",

...   category: "meals",

...   serving: "Dining"

... })

{

        "acknowledged" : true,

        "insertedId" : ObjectId("68da278236cd0eb3e2337c09")

}
>
> db.restaurant.insertOne({

...   name: "Mumbai Diner",

...   year: 2014,

...   location: "Andheri East",

...   contact: "9123987654",

...   email: "mumbaidiner@gmail.com",

...   nos_of_days_open: 360,

...   city: "Mumbai",

...   category: "meals",

...   serving: "Dining"

... })

{

        "acknowledged" : true,

        "insertedId" : ObjectId("68da278236cd0eb3e2337c0a")

}
> db.foodItem.find({ category: "juices" }).pretty()

{

        "_id" : ObjectId("68da275836cd0eb3e2337c02"),

        "name" : "Orange Juice",

        "calories" : 80,

        "brand" : "BTW",

        "category" : "juices",

        "price" : 50

}

{

        "_id" : ObjectId("68da276836cd0eb3e2337c04"),

        "name" : "Mango Juice",

        "calories" : 90,

        "brand" : "Tropicana",

        "category" : "juices",

        "price" : 60

}
> db.restaurant.find({ city: { $in: ["Delhi", "Mumbai"] } }).pretty()

{

        "_id" : ObjectId("68da277636cd0eb3e2337c06"),

        "name" : "Delicious Bites",

        "year" : 2010,

        "location" : "Connaught Place",

        "contact" : "9876543210",

        "email" : "contact@deliciousbites.com",

        "nos_of_days_open" : 365,

        "city" : "Delhi",

        "category" : "meals",

        "serving" : "Dining"

}

{

        "_id" : ObjectId("68da277636cd0eb3e2337c07"),

        "name" : "Juice Corner",

        "year" : 2015,

        "location" : "Bandra West",

        "contact" : "9123456780",

        "email" : "info@juicecorner.com",

        "nos_of_days_open" : 300,

        "city" : "Mumbai",

        "category" : "juices",

        "serving" : "Takeaway"

}

{

        "_id" : ObjectId("68da278236cd0eb3e2337c09"),

        "name" : "City Meals",

        "year" : 2012,

        "location" : "Saket",

        "contact" : "9871234567",

        "email" : "citymeals@food.com",

        "nos_of_days_open" : 350,

        "city" : "Delhi",

        "category" : "meals",

        "serving" : "Dining"

}

{

        "_id" : ObjectId("68da278236cd0eb3e2337c0a"),

        "name" : "Mumbai Diner",

        "year" : 2014,

        "location" : "Andheri East",

        "contact" : "9123987654",

        "email" : "mumbaidiner@gmail.com",

        "nos_of_days_open" : 360,

        "city" : "Mumbai",

        "category" : "meals",

        "serving" : "Dining"

}
> db.foodItem.updateOne(

...   { category: "snack" },

...   { $inc: { price: 10 } }

... )

{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 1 }
> db.restaurant.updateOne(

...   { city: "Delhi" },

...   { $set: { location: "New Delhi Location" } }

... )

{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 1 }
> // Delete one food item belonging to brand Haldiram
> db.foodItem.deleteOne({ brand: "Haldiram" })

{ "acknowledged" : true, "deletedCount" : 1 }
>
> // Delete all food items belonging to category juices
> db.foodItem.deleteMany({ category: "juices" })

{ "acknowledged" : true, "deletedCount" : 2 }
>
 ========================================================================================================
MongoDB shell version v4.2.0
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("d7f5d2bc-2351-423f-b5ec-08ab84a0c7c6") }
MongoDB server version: 4.2.0
Server has startup warnings:
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten]
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten]
---
Enable MongoDB's free cloud-based monitoring service, which will then receive and display
metrics about your deployment (disk utilization, CPU, operation statistics, etc).

The monitoring data will be available on a MongoDB website with a unique URL accessible to you
and anyone you share the URL with. MongoDB may use this information to make product
improvements and to suggest MongoDB products and deployment options to you.

To enable free monitoring, run the following command: db.enableFreeMonitoring()
To permanently disable this reminder, run the following command: db.disableFreeMonitoring()
---

> show collections
> use myDatabase
switched to db myDatabase
> show collections
foodItem
restaurant
restaurants
> db.restaurants.find().pretty()
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2d"),
        "name" : "Delicious Bites",
        "year" : 2010,
        "location" : "Connaught Place",
        "contact" : "9876543210",
        "email" : "contact@deliciousbites.com",
        "nos_of_days_open" : 365,
        "city" : "Delhi",
        "category" : "meals",
        "serving" : "Dining"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2e"),
        "name" : "Juice Corner",
        "year" : 2015,
        "location" : "Bandra West",
        "contact" : "9123456780",
        "email" : "info@juicecorner.com",
        "nos_of_days_open" : 300,
        "city" : "Mumbai",
        "category" : "juices",
        "serving" : "Takeaway"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2f"),
        "name" : "Snack Shack",
        "year" : 2018,
        "location" : "MG Road",
        "contact" : "9988776655",
        "email" : "snackshack@gmail.com",
        "nos_of_days_open" : 200,
        "city" : "Bangalore",
        "category" : "snack",
        "serving" : "Buffet"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f30"),
        "name" : "City Meals",
        "year" : 2012,
        "location" : "Saket",
        "contact" : "9871234567",
        "email" : "citymeals@food.com",
        "nos_of_days_open" : 350,
        "city" : "Delhi",
        "category" : "meals",
        "serving" : "Dining"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f31"),
        "name" : "Mumbai Diner",
        "year" : 2014,
        "location" : "Andheri East",
        "contact" : "9123987654",
        "email" : "mumbaidiner@gmail.com",
        "nos_of_days_open" : 360,
        "city" : "Mumbai",
        "category" : "meals",
        "serving" : "Dining"
}
> db.cities.insertMany([
...     {"name": "Seoul", "country": "South Korea", "continent": "Asia", "population": 25.674 },
...     {"name": "Mumbai", "country": "India", "continent": "Asia", "population": 19.980 },
...     {"name": "Lagos", "country": "Nigeria", "continent": "Africa", "population": 13.463 },
...     {"name": "Beijing", "country": "China", "continent": "Asia", "population": 19.618 },
...     {"name": "Shanghai", "country": "China", "continent": "Asia", "population": 25.582 },
...     {"name": "Osaka", "country": "Japan", "continent": "Asia", "population": 19.281 },
...     {"name": "Cairo", "country": "Egypt", "continent": "Africa", "population": 20.076 },
...     {"name": "Tokyo", "country": "Japan", "continent": "Asia", "population": 37.400 },
...     {"name": "Karachi", "country": "Pakistan", "continent": "Asia", "population": 15.400 },
...     {"name": "Dhaka", "country": "Bangladesh", "continent": "Asia", "population": 19.578 },
...     {"name": "Rio de Janeiro", "country": "Brazil", "continent": "South America", "population": 13.293 },
...     {"name": "São Paulo", "country": "Brazil", "continent": "South America", "population": 21.650 },
...     {"name": "Mexico City", "country": "Mexico", "continent": "North America", "population": 21.581 },
...     {"name": "Delhi", "country": "India", "continent": "Asia", "population": 28.514 },
...     {"name": "Buenos Aires", "country": "Argentina", "continent": "South America", "population": 14.967 },
...     {"name": "Kolkata", "country": "India", "continent": "Asia", "population": 14.681 },
...     {"name": "New York", "country": "United States", "continent": "North America", "population": 18.819 },
...     {"name": "Manila", "country": "Philippines", "continent": "Asia", "population": 13.482 },
...     {"name": "Chongqing", "country": "China", "continent": "Asia", "population": 14.838 },
...     {"name": "Istanbul", "country": "Turkey", "continent": "Europe", "population": 14.751 }
... ])
{
        "acknowledged" : true,
        "insertedIds" : [
                ObjectId("68da345fa271b7236407d584"),
                ObjectId("68da345fa271b7236407d585"),
                ObjectId("68da345fa271b7236407d586"),
                ObjectId("68da345fa271b7236407d587"),
                ObjectId("68da345fa271b7236407d588"),
                ObjectId("68da345fa271b7236407d589"),
                ObjectId("68da345fa271b7236407d58a"),
                ObjectId("68da345fa271b7236407d58b"),
                ObjectId("68da345fa271b7236407d58c"),
                ObjectId("68da345fa271b7236407d58d"),
                ObjectId("68da345fa271b7236407d58e"),
                ObjectId("68da345fa271b7236407d58f"),
                ObjectId("68da345fa271b7236407d590"),
                ObjectId("68da345fa271b7236407d591"),
                ObjectId("68da345fa271b7236407d592"),
                ObjectId("68da345fa271b7236407d593"),
                ObjectId("68da345fa271b7236407d594"),
                ObjectId("68da345fa271b7236407d595"),
                ObjectId("68da345fa271b7236407d596"),
                ObjectId("68da345fa271b7236407d597")
        ]
}
> db.cities.count()
20
> db.cities.aggreagate([
... {
... $group:{
... "_id":{"continent":"$continent",
... "country":"$country"}
... }])
... ,
=======================================================================================================================
db.cities.aggregate([
 
  {
    $group: {
      _id: "$country",
      largestCity: { $first: "$name" },
      population: { $first: "$population" }
    }
  },
  { $sort: { population: -1 } }
])
===============================================================================================================
$project

$max

$min

$sum

$unwind

$multiply

$gte / $lte

$gt / $lt

$first

$avg

$last

$sort

$match

$bucket ( boundary prupose)

 =============================================================================================================

MongoDB shell version v4.2.0
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("d7f5d2bc-2351-423f-b5ec-08ab84a0c7c6") }
MongoDB server version: 4.2.0
Server has startup warnings:
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten]
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2025-09-29T11:13:14.272+0530 I  CONTROL  [initandlisten]
---
Enable MongoDB's free cloud-based monitoring service, which will then receive and display
metrics about your deployment (disk utilization, CPU, operation statistics, etc).

The monitoring data will be available on a MongoDB website with a unique URL accessible to you
and anyone you share the URL with. MongoDB may use this information to make product
improvements and to suggest MongoDB products and deployment options to you.

To enable free monitoring, run the following command: db.enableFreeMonitoring()
To permanently disable this reminder, run the following command: db.disableFreeMonitoring()
---

> show collections
> use myDatabase
switched to db myDatabase
> show collections
foodItem
restaurant
restaurants
> db.restaurants.find().pretty()
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2d"),
        "name" : "Delicious Bites",
        "year" : 2010,
        "location" : "Connaught Place",
        "contact" : "9876543210",
        "email" : "contact@deliciousbites.com",
        "nos_of_days_open" : 365,
        "city" : "Delhi",
        "category" : "meals",
        "serving" : "Dining"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2e"),
        "name" : "Juice Corner",
        "year" : 2015,
        "location" : "Bandra West",
        "contact" : "9123456780",
        "email" : "info@juicecorner.com",
        "nos_of_days_open" : 300,
        "city" : "Mumbai",
        "category" : "juices",
        "serving" : "Takeaway"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f2f"),
        "name" : "Snack Shack",
        "year" : 2018,
        "location" : "MG Road",
        "contact" : "9988776655",
        "email" : "snackshack@gmail.com",
        "nos_of_days_open" : 200,
        "city" : "Bangalore",
        "category" : "snack",
        "serving" : "Buffet"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f30"),
        "name" : "City Meals",
        "year" : 2012,
        "location" : "Saket",
        "contact" : "9871234567",
        "email" : "citymeals@food.com",
        "nos_of_days_open" : 350,
        "city" : "Delhi",
        "category" : "meals",
        "serving" : "Dining"
}
{
        "_id" : ObjectId("68da2b678ee11f27e68a2f31"),
        "name" : "Mumbai Diner",
        "year" : 2014,
        "location" : "Andheri East",
        "contact" : "9123987654",
        "email" : "mumbaidiner@gmail.com",
        "nos_of_days_open" : 360,
        "city" : "Mumbai",
        "category" : "meals",
        "serving" : "Dining"
}
> db.cities.insertMany([
...     {"name": "Seoul", "country": "South Korea", "continent": "Asia", "population": 25.674 },
...     {"name": "Mumbai", "country": "India", "continent": "Asia", "population": 19.980 },
...     {"name": "Lagos", "country": "Nigeria", "continent": "Africa", "population": 13.463 },
...     {"name": "Beijing", "country": "China", "continent": "Asia", "population": 19.618 },
...     {"name": "Shanghai", "country": "China", "continent": "Asia", "population": 25.582 },
...     {"name": "Osaka", "country": "Japan", "continent": "Asia", "population": 19.281 },
...     {"name": "Cairo", "country": "Egypt", "continent": "Africa", "population": 20.076 },
...     {"name": "Tokyo", "country": "Japan", "continent": "Asia", "population": 37.400 },
...     {"name": "Karachi", "country": "Pakistan", "continent": "Asia", "population": 15.400 },
...     {"name": "Dhaka", "country": "Bangladesh", "continent": "Asia", "population": 19.578 },
...     {"name": "Rio de Janeiro", "country": "Brazil", "continent": "South America", "population": 13.293 },
...     {"name": "São Paulo", "country": "Brazil", "continent": "South America", "population": 21.650 },
...     {"name": "Mexico City", "country": "Mexico", "continent": "North America", "population": 21.581 },
...     {"name": "Delhi", "country": "India", "continent": "Asia", "population": 28.514 },
...     {"name": "Buenos Aires", "country": "Argentina", "continent": "South America", "population": 14.967 },
...     {"name": "Kolkata", "country": "India", "continent": "Asia", "population": 14.681 },
...     {"name": "New York", "country": "United States", "continent": "North America", "population": 18.819 },
...     {"name": "Manila", "country": "Philippines", "continent": "Asia", "population": 13.482 },
...     {"name": "Chongqing", "country": "China", "continent": "Asia", "population": 14.838 },
...     {"name": "Istanbul", "country": "Turkey", "continent": "Europe", "population": 14.751 }
... ])
{
        "acknowledged" : true,
        "insertedIds" : [
                ObjectId("68da345fa271b7236407d584"),
                ObjectId("68da345fa271b7236407d585"),
                ObjectId("68da345fa271b7236407d586"),
                ObjectId("68da345fa271b7236407d587"),
                ObjectId("68da345fa271b7236407d588"),
                ObjectId("68da345fa271b7236407d589"),
                ObjectId("68da345fa271b7236407d58a"),
                ObjectId("68da345fa271b7236407d58b"),
                ObjectId("68da345fa271b7236407d58c"),
                ObjectId("68da345fa271b7236407d58d"),
                ObjectId("68da345fa271b7236407d58e"),
                ObjectId("68da345fa271b7236407d58f"),
                ObjectId("68da345fa271b7236407d590"),
                ObjectId("68da345fa271b7236407d591"),
                ObjectId("68da345fa271b7236407d592"),
                ObjectId("68da345fa271b7236407d593"),
                ObjectId("68da345fa271b7236407d594"),
                ObjectId("68da345fa271b7236407d595"),
                ObjectId("68da345fa271b7236407d596"),
                ObjectId("68da345fa271b7236407d597")
        ]
}
> db.cities.count()
20
> db.cities.aggreagate([
... {
... $group:{
... "_id":{"continent":"$continent",
... "country":"$country"}
... }])
...
... db.cities.aggregate([
...   { $sort: { population: -1 } },
...   {
...     $group: {
...       _id: "$country",
...       largestCity: { $first: "$name" },
...       population: { $first: "$population" }
...     }
...   },
...   { $sort: { population: -1 } }
... ])
...
...
> db.cities.aggregate([
...   { $sort: { population: -1 } },
...   {
...     $group: {
...       _id: "$country",
...       largestCity: { $first: "$name" },
...       population: { $first: "$population" }
...     }
...   },
...   { $sort: { population: -1 } }
... ])
{ "_id" : "Japan", "largestCity" : "Tokyo", "population" : 37.4 }
{ "_id" : "India", "largestCity" : "Delhi", "population" : 28.514 }
{ "_id" : "South Korea", "largestCity" : "Seoul", "population" : 25.674 }
{ "_id" : "China", "largestCity" : "Shanghai", "population" : 25.582 }
{ "_id" : "Brazil", "largestCity" : "São Paulo", "population" : 21.65 }
{ "_id" : "Mexico", "largestCity" : "Mexico City", "population" : 21.581 }
{ "_id" : "Egypt", "largestCity" : "Cairo", "population" : 20.076 }
{ "_id" : "Bangladesh", "largestCity" : "Dhaka", "population" : 19.578 }
{ "_id" : "United States", "largestCity" : "New York", "population" : 18.819 }
{ "_id" : "Pakistan", "largestCity" : "Karachi", "population" : 15.4 }
{ "_id" : "Argentina", "largestCity" : "Buenos Aires", "population" : 14.967 }
{ "_id" : "Turkey", "largestCity" : "Istanbul", "population" : 14.751 }
{ "_id" : "Philippines", "largestCity" : "Manila", "population" : 13.482 }
{ "_id" : "Nigeria", "largestCity" : "Lagos", "population" : 13.463 }
> db.cities.aggregate([
...
...   {
...     $group: {
...       _id: "$country",
...       largestCity: { $first: "$name" },
...       population: { $first: "$population" }
...     }
...   },
...   { $sort: { population: -1 } }
... ])
{ "_id" : "South Korea", "largestCity" : "Seoul", "population" : 25.674 }
{ "_id" : "Mexico", "largestCity" : "Mexico City", "population" : 21.581 }
{ "_id" : "Egypt", "largestCity" : "Cairo", "population" : 20.076 }
{ "_id" : "India", "largestCity" : "Mumbai", "population" : 19.98 }
{ "_id" : "China", "largestCity" : "Beijing", "population" : 19.618 }
{ "_id" : "Bangladesh", "largestCity" : "Dhaka", "population" : 19.578 }
{ "_id" : "Japan", "largestCity" : "Osaka", "population" : 19.281 }
{ "_id" : "United States", "largestCity" : "New York", "population" : 18.819 }
{ "_id" : "Pakistan", "largestCity" : "Karachi", "population" : 15.4 }
{ "_id" : "Argentina", "largestCity" : "Buenos Aires", "population" : 14.967 }
{ "_id" : "Turkey", "largestCity" : "Istanbul", "population" : 14.751 }
{ "_id" : "Philippines", "largestCity" : "Manila", "population" : 13.482 }
{ "_id" : "Nigeria", "largestCity" : "Lagos", "population" : 13.463 }
{ "_id" : "Brazil", "largestCity" : "Rio de Janeiro", "population" : 13.293 }
> db.products.insertMany([
...   {
...     name: "Laptop Pro",
...     category: "Electronics",
...     price: 1200,
...     stock: 50,
...     ratings: [{ user: "U1", score: 5 }, { user: "U2", score: 4 }],
...     supplier: { name: "TechSupplier", country: "USA" },
...     tags: ["premium", "lightweight"],
...     createdAt: ISODate("2024-08-15T10:00:00Z")
...   },
...   {
...     name: "Smartphone X",
...     category: "Electronics",
...     price: 800,
...     stock: 100,
...     ratings: [{ user: "U3", score: 4 }, { user: "U4", score: 3 }],
...     supplier: { name: "MobileWorld", country: "China" },
...     tags: ["android", "fast"],
...     createdAt: ISODate("2024-09-10T12:30:00Z")
...   },
...   {
...     name: "Wireless Headphones",
...     category: "Electronics",
...     price: 150,
...     stock: 200,
...     ratings: [{ user: "U5", score: 4 }, { user: "U6", score: 5 }],
...     supplier: { name: "SoundPro", country: "Germany" },
...     tags: ["audio", "bluetooth"],
...     createdAt: ISODate("2024-10-01T09:20:00Z")
...   },
...   {
...     name: "Coffee Maker",
...     category: "Home Appliances",
...     price: 120,
...     stock: 40,
...     ratings: [{ user: "U7", score: 3 }, { user: "U8", score: 4 }],
...     supplier: { name: "HomeTech", country: "Italy" },
...     tags: ["kitchen", "coffee"],
...     createdAt: ISODate("2024-07-25T14:10:00Z")
...   },
...   {
...     name: "Refrigerator XL",
...     category: "Home Appliances",
...     price: 900,
...     stock: 15,
...     ratings: [{ user: "U9", score: 5 }, { user: "U10", score: 5 }],
...     supplier: { name: "CoolingCorp", country: "USA" },
...     tags: ["kitchen", "cooling"],
...     createdAt: ISODate("2024-06-05T08:45:00Z")
...   },
...   {
...     name: "Office Chair",
...     category: "Furniture",
...     price: 300,
...     stock: 25,
...     ratings: [{ user: "U11", score: 4 }, { user: "U12", score: 3 }],
...     supplier: { name: "FurniCo", country: "India" },
...     tags: ["ergonomic", "comfort"],
...     createdAt: ISODate("2024-05-12T16:00:00Z")
...   },
...   {
...     name: "Dining Table Set",
...     category: "Furniture",
...     price: 700,
...     stock: 10,
...     ratings: [{ user: "U13", score: 5 }, { user: "U14", score: 4 }],
...     supplier: { name: "WoodArt", country: "India" },
...     tags: ["wooden", "dining"],
...     createdAt: ISODate("2024-08-02T11:30:00Z")
...   },
...   {
...     name: "T-Shirt",
...     category: "Clothing",
...     price: 25,
...     stock: 500,
...     ratings: [{ user: "U15", score: 4 }, { user: "U16", score: 3 }],
...     supplier: { name: "FashionHub", country: "Bangladesh" },
...     tags: ["casual", "cotton"],
...     createdAt: ISODate("2024-09-18T18:10:00Z")
...   },
...   {
...     name: "Running Shoes",
...     category: "Clothing",
...     price: 120,
...     stock: 150,
...     ratings: [{ user: "U17", score: 5 }, { user: "U18", score: 4 }],
...     supplier: { name: "Sporty", country: "Vietnam" },
...     tags: ["sports", "lightweight"],
...     createdAt: ISODate("2024-08-28T07:50:00Z")
...   },
...   {
...     name: "Tablet S",
...     category: "Electronics",
...     price: 600,
...     stock: 80,
...     ratings: [{ user: "U19", score: 4 }, { user: "U20", score: 5 }],
...     supplier: { name: "GizmoTech", country: "South Korea" },
...     tags: ["tablet", "portable"],
...     createdAt: ISODate("2024-09-05T13:25:00Z")
...   }
... ])
{
        "acknowledged" : true,
        "insertedIds" : [
                ObjectId("68da57c3a271b7236407d598"),
                ObjectId("68da57c3a271b7236407d599"),
                ObjectId("68da57c3a271b7236407d59a"),
                ObjectId("68da57c3a271b7236407d59b"),
                ObjectId("68da57c3a271b7236407d59c"),
                ObjectId("68da57c3a271b7236407d59d"),
                ObjectId("68da57c3a271b7236407d59e"),
                ObjectId("68da57c3a271b7236407d59f"),
                ObjectId("68da57c3a271b7236407d5a0"),
                ObjectId("68da57c3a271b7236407d5a1")
        ]
}
> db.products.find({ price: { $gte: 1000 } }).pretty()
{
        "_id" : ObjectId("68da57c3a271b7236407d598"),
        "name" : "Laptop Pro",
        "category" : "Electronics",
        "price" : 1200,
        "stock" : 50,
        "ratings" : [
                {
                        "user" : "U1",
                        "score" : 5
                },
                {
                        "user" : "U2",
                        "score" : 4
                }
        ],
        "supplier" : {
                "name" : "TechSupplier",
                "country" : "USA"
        },
        "tags" : [
                "premium",
                "lightweight"
        ],
        "createdAt" : ISODate("2024-08-15T10:00:00Z")
}
>
> db.products.aggregate([
...   {
...     $group: {
...       _id: "$category",
...       totalProducts: { $sum: 1 }
...   }
...   }
... ])
{ "_id" : "Furniture", "totalProducts" : 2 }
{ "_id" : "Electronics", "totalProducts" : 4 }
{ "_id" : "Home Appliances", "totalProducts" : 2 }
{ "_id" : "Clothing", "totalProducts" : 2 }
>
> db.products.aggregate([
...   {
...     $group: {
...       _id: "$category",
...       maxPrice: { $max: "$price" },
...       minPrice: { $min: "$price" }
...     }
...   }
... ])
{ "_id" : "Clothing", "maxPrice" : 120, "minPrice" : 25 }
{ "_id" : "Electronics", "maxPrice" : 1200, "minPrice" : 150 }
{ "_id" : "Furniture", "maxPrice" : 700, "minPrice" : 300 }
{ "_id" : "Home Appliances", "maxPrice" : 900, "minPrice" : 120 }
> db.products.find({}, { name: 1, price: 1, _id: 0 })
{ "name" : "Laptop Pro", "price" : 1200 }
{ "name" : "Smartphone X", "price" : 800 }
{ "name" : "Wireless Headphones", "price" : 150 }
{ "name" : "Coffee Maker", "price" : 120 }
{ "name" : "Refrigerator XL", "price" : 900 }
{ "name" : "Office Chair", "price" : 300 }
{ "name" : "Dining Table Set", "price" : 700 }
{ "name" : "T-Shirt", "price" : 25 }
{ "name" : "Running Shoes", "price" : 120 }
{ "name" : "Tablet S", "price" : 600 }
>   .sort({ price: -1 })
2025-09-29T15:32:08.502+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
>   .limit(3)
2025-09-29T15:32:08.523+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
> db.products.find({}, { name: 1, price: 1, _id: 0 })
{ "name" : "Laptop Pro", "price" : 1200 }
{ "name" : "Smartphone X", "price" : 800 }
{ "name" : "Wireless Headphones", "price" : 150 }
{ "name" : "Coffee Maker", "price" : 120 }
{ "name" : "Refrigerator XL", "price" : 900 }
{ "name" : "Office Chair", "price" : 300 }
{ "name" : "Dining Table Set", "price" : 700 }
{ "name" : "T-Shirt", "price" : 25 }
{ "name" : "Running Shoes", "price" : 120 }
{ "name" : "Tablet S", "price" : 600 }
>   .sort({ price: -1 })
2025-09-29T15:32:43.179+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
>   .limit(3)
2025-09-29T15:32:43.196+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
> db.products.find({}, { name: 1, price: 1, _id: 0 })
{ "name" : "Laptop Pro", "price" : 1200 }
{ "name" : "Smartphone X", "price" : 800 }
{ "name" : "Wireless Headphones", "price" : 150 }
{ "name" : "Coffee Maker", "price" : 120 }
{ "name" : "Refrigerator XL", "price" : 900 }
{ "name" : "Office Chair", "price" : 300 }
{ "name" : "Dining Table Set", "price" : 700 }
{ "name" : "T-Shirt", "price" : 25 }
{ "name" : "Running Shoes", "price" : 120 }
{ "name" : "Tablet S", "price" : 600 }
>   .sort({ price: -1 })
2025-09-29T15:33:21.817+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
>   .limit(3)
2025-09-29T15:33:21.832+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
> db.products.insertMany([
...   {
...     name: "Laptop Pro",
...     category: "Electronics",
...     price: 1200,
...     stock: 50,
...     ratings: [{ user: "U1", score: 5 }, { user: "U2", score: 4 }],
...     supplier: { name: "TechSupplier", country: "USA" },
...     tags: ["premium", "lightweight"],
...     createdAt: ISODate("2024-08-15T10:00:00Z")
...   },
...   {
...     name: "Smartphone X",
...     category: "Electronics",
...     price: 800,
...     stock: 100,
...     ratings: [{ user: "U3", score: 4 }, { user: "U4", score: 3 }],
...     supplier: { name: "MobileWorld", country: "China" },
...     tags: ["android", "fast"],
...     createdAt: ISODate("2024-09-10T12:30:00Z")
...   },
...   {
...     name: "Wireless Headphones",
...     category: "Electronics",
...     price: 150,
...     stock: 200,
...     ratings: [{ user: "U5", score: 4 }, { user: "U6", score: 5 }],
...     supplier: { name: "SoundPro", country: "Germany" },
...     tags: ["audio", "bluetooth"],
...     createdAt: ISODate("2024-10-01T09:20:00Z")
...   },
...   {
...     name: "Coffee Maker",
...     category: "Home Appliances",
...     price: 120,
...     stock: 40,
...     ratings: [{ user: "U7", score: 3 }, { user: "U8", score: 4 }],
...     supplier: { name: "HomeTech", country: "Italy" },
...     tags: ["kitchen", "coffee"],
...     createdAt: ISODate("2024-07-25T14:10:00Z")
...   },
...   {
...     name: "Refrigerator XL",
...     category: "Home Appliances",
...     price: 900,
...     stock: 15,
...     ratings: [{ user: "U9", score: 5 }, { user: "U10", score: 5 }],
...     supplier: { name: "CoolingCorp", country: "USA" },
...     tags: ["kitchen", "cooling"],
...     createdAt: ISODate("2024-06-05T08:45:00Z")
...   },
...   {
...     name: "Office Chair",
...     category: "Furniture",
...     price: 300,
...     stock: 25,
...     ratings: [{ user: "U11", score: 4 }, { user: "U12", score: 3 }],
...     supplier: { name: "FurniCo", country: "India" },
...     tags: ["ergonomic", "comfort"],
...     createdAt: ISODate("2024-05-12T16:00:00Z")
...   },
...   {
...     name: "Dining Table Set",
...     category: "Furniture",
...     price: 700,
...     stock: 10,
...     ratings: [{ user: "U13", score: 5 }, { user: "U14", score: 4 }],
...     supplier: { name: "WoodArt", country: "India" },
...     tags: ["wooden", "dining"],
...     createdAt: ISODate("2024-08-02T11:30:00Z")
...   },
...   {
...     name: "T-Shirt",
...     category: "Clothing",
...     price: 25,
...     stock: 500,
...     ratings: [{ user: "U15", score: 4 }, { user: "U16", score: 3 }],
...     supplier: { name: "FashionHub", country: "Bangladesh" },
...     tags: ["casual", "cotton"],
...     createdAt: ISODate("2024-09-18T18:10:00Z")
...   },
...   {
...     name: "Running Shoes",
...     category: "Clothing",
...     price: 120,
...     stock: 150,
...     ratings: [{ user: "U17", score: 5 }, { user: "U18", score: 4 }],
...     supplier: { name: "Sporty", country: "Vietnam" },
...     tags: ["sports", "lightweight"],
...     createdAt: ISODate("2024-08-28T07:50:00Z")
...   },
...   {
...     name: "Tablet S",
...     category: "Electronics",
...     price: 600,
...     stock: 80,
...     ratings: [{ user: "U19", score: 4 }, { user: "U20", score: 5 }],
...     supplier: { name: "GizmoTech", country: "South Korea" },
...     tags: ["tablet", "portable"],
...     createdAt: ISODate("2024-09-05T13:25:00Z")
...   }
... ])
{
        "acknowledged" : true,
        "insertedIds" : [
                ObjectId("68da59a2a271b7236407d5a2"),
                ObjectId("68da59a2a271b7236407d5a3"),
                ObjectId("68da59a2a271b7236407d5a4"),
                ObjectId("68da59a2a271b7236407d5a5"),
                ObjectId("68da59a2a271b7236407d5a6"),
                ObjectId("68da59a2a271b7236407d5a7"),
                ObjectId("68da59a2a271b7236407d5a8"),
                ObjectId("68da59a2a271b7236407d5a9"),
                ObjectId("68da59a2a271b7236407d5aa"),
                ObjectId("68da59a2a271b7236407d5ab")
        ]
}
>
>

> db.products.aggregate([
...   {
...     $group: {
...       _id: "$supplier.country",
...       averagePrice: { $avg: "$price" }
...     }
...   }
... ])
{ "_id" : "USA", "averagePrice" : 1050 }
{ "_id" : "Vietnam", "averagePrice" : 120 }
{ "_id" : "Italy", "averagePrice" : 120 }
{ "_id" : "South Korea", "averagePrice" : 600 }
{ "_id" : "Germany", "averagePrice" : 150 }
{ "_id" : "Bangladesh", "averagePrice" : 25 }
{ "_id" : "India", "averagePrice" : 500 }
{ "_id" : "China", "averagePrice" : 800 }
>
> db.products.countDocuments({ stock: { $lte: 10 } })
2
> db.products.aggregate([
...   {
...     $project: {
...       category: 1,
...       stockValue: { $multiply: ["$price", "$stock"] }  // calculate price * stock
...     }
...   },
...   {
...     $group: {
...       _id: "$category",
...       totalStockValue: { $sum: "$stockValue" }         // sum stock values per category
...     }
...   }
... ])
{ "_id" : "Furniture", "totalStockValue" : 29000 }
{ "_id" : "Home Appliances", "totalStockValue" : 36600 }
{ "_id" : "Clothing", "totalStockValue" : 61000 }
{ "_id" : "Electronics", "totalStockValue" : 436000 }
> db.products.find({}, { _id: 0, name: 1, createdAt: 1 })
{ "name" : "Laptop Pro", "createdAt" : ISODate("2024-08-15T10:00:00Z") }
{ "name" : "Smartphone X", "createdAt" : ISODate("2024-09-10T12:30:00Z") }
{ "name" : "Wireless Headphones", "createdAt" : ISODate("2024-10-01T09:20:00Z") }
{ "name" : "Coffee Maker", "createdAt" : ISODate("2024-07-25T14:10:00Z") }
{ "name" : "Refrigerator XL", "createdAt" : ISODate("2024-06-05T08:45:00Z") }
{ "name" : "Office Chair", "createdAt" : ISODate("2024-05-12T16:00:00Z") }
{ "name" : "Dining Table Set", "createdAt" : ISODate("2024-08-02T11:30:00Z") }
{ "name" : "T-Shirt", "createdAt" : ISODate("2024-09-18T18:10:00Z") }
{ "name" : "Running Shoes", "createdAt" : ISODate("2024-08-28T07:50:00Z") }
{ "name" : "Tablet S", "createdAt" : ISODate("2024-09-05T13:25:00Z") }
{ "name" : "Laptop Pro", "createdAt" : ISODate("2024-08-15T10:00:00Z") }
{ "name" : "Smartphone X", "createdAt" : ISODate("2024-09-10T12:30:00Z") }
{ "name" : "Wireless Headphones", "createdAt" : ISODate("2024-10-01T09:20:00Z") }
{ "name" : "Coffee Maker", "createdAt" : ISODate("2024-07-25T14:10:00Z") }
{ "name" : "Refrigerator XL", "createdAt" : ISODate("2024-06-05T08:45:00Z") }
{ "name" : "Office Chair", "createdAt" : ISODate("2024-05-12T16:00:00Z") }
{ "name" : "Dining Table Set", "createdAt" : ISODate("2024-08-02T11:30:00Z") }
{ "name" : "T-Shirt", "createdAt" : ISODate("2024-09-18T18:10:00Z") }
{ "name" : "Running Shoes", "createdAt" : ISODate("2024-08-28T07:50:00Z") }
{ "name" : "Tablet S", "createdAt" : ISODate("2024-09-05T13:25:00Z") }
>   .sort({ createdAt: -1 })
2025-09-29T15:37:34.643+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
>   .limit(5)
2025-09-29T15:37:34.656+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
> db.products.find({}, { _id: 0, name: 1, createdAt: 1 })
{ "name" : "Laptop Pro", "createdAt" : ISODate("2024-08-15T10:00:00Z") }
{ "name" : "Smartphone X", "createdAt" : ISODate("2024-09-10T12:30:00Z") }
{ "name" : "Wireless Headphones", "createdAt" : ISODate("2024-10-01T09:20:00Z") }
{ "name" : "Coffee Maker", "createdAt" : ISODate("2024-07-25T14:10:00Z") }
{ "name" : "Refrigerator XL", "createdAt" : ISODate("2024-06-05T08:45:00Z") }
{ "name" : "Office Chair", "createdAt" : ISODate("2024-05-12T16:00:00Z") }
{ "name" : "Dining Table Set", "createdAt" : ISODate("2024-08-02T11:30:00Z") }
{ "name" : "T-Shirt", "createdAt" : ISODate("2024-09-18T18:10:00Z") }
{ "name" : "Running Shoes", "createdAt" : ISODate("2024-08-28T07:50:00Z") }
{ "name" : "Tablet S", "createdAt" : ISODate("2024-09-05T13:25:00Z") }
{ "name" : "Laptop Pro", "createdAt" : ISODate("2024-08-15T10:00:00Z") }
{ "name" : "Smartphone X", "createdAt" : ISODate("2024-09-10T12:30:00Z") }
{ "name" : "Wireless Headphones", "createdAt" : ISODate("2024-10-01T09:20:00Z") }
{ "name" : "Coffee Maker", "createdAt" : ISODate("2024-07-25T14:10:00Z") }
{ "name" : "Refrigerator XL", "createdAt" : ISODate("2024-06-05T08:45:00Z") }
{ "name" : "Office Chair", "createdAt" : ISODate("2024-05-12T16:00:00Z") }
{ "name" : "Dining Table Set", "createdAt" : ISODate("2024-08-02T11:30:00Z") }
{ "name" : "T-Shirt", "createdAt" : ISODate("2024-09-18T18:10:00Z") }
{ "name" : "Running Shoes", "createdAt" : ISODate("2024-08-28T07:50:00Z") }
{ "name" : "Tablet S", "createdAt" : ISODate("2024-09-05T13:25:00Z") }
>   .sort({ createdAt: -1 })
2025-09-29T15:38:31.836+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
>   .limit(5)
2025-09-29T15:38:31.847+0530 E  QUERY    [js] uncaught exception: SyntaxError: expected expression, got '.' :
@(shell):1:0
> Q9. Find all categories having more than 5 products.
... db.products.aggregate([
...   {
...     $group: {
...       _id: "$category",
...       productCount: { $sum: 1 }
...     }
...   },
...   {
...     $match: {
...       productCount: { $gt: 5 }
...     }
...   }
... ])
2025-09-29T15:39:46.561+0530 E  QUERY    [js] uncaught exception: SyntaxError: unexpected token: identifier :
@(shell):1:9
> db.products.aggregate([
...   {
...     $group: {
...       _id: "$category",
...       productCount: { $sum: 1 }
...     }
...   },
...   {
...     $match: {
...       productCount: { $gt: 5 }
...     }
...   }
... ])
{ "_id" : "Electronics", "productCount" : 8 }
> db.products.aggregate([
...   {
...     $project: {
...       category: 1,
...       revenue: { $multiply: ["$price", "$stock"] }  // calculate revenue for each product
...     }
...   },
...   {
...     $group: {
...       _id: "$category",
...       totalRevenue: { $sum: "$revenue" }            // sum revenue per category
...     }
...   },
...   {
...     $sort: { totalRevenue: -1 }                      // sort descending by totalRevenue
...   },
...   {
...     $limit: 2                                       // get top 2 categories
...   }
... ])
{ "_id" : "Electronics", "totalRevenue" : 436000 }
{ "_id" : "Clothing", "totalRevenue" : 61000 }
> db.products.aggregate([
...   {
...     $addFields: {
...       avgRating: { $avg: "$ratings.score" }
...     }
...   },
...   {
...     $sort: { category: 1, avgRating: -1 }     },
...   {
...     $group: {
...       _id: "$category",
...       topProduct: { $first: "$$ROOT" }
...     }
...   },
...   {
...     $project: {
...       _id: 0,
...       category: "$_id",
...       productName: "$topProduct.name",
...       avgRating: "$topProduct.avgRating",
...       price: "$topProduct.price",
...       stock: "$topProduct.stock"
...     }
...   }
... ])
{ "category" : "Furniture", "productName" : "Dining Table Set", "avgRating" : 4.5, "price" : 700, "stock" : 10 }
{ "category" : "Clothing", "productName" : "Running Shoes", "avgRating" : 4.5, "price" : 120, "stock" : 150 }
{ "category" : "Home Appliances", "productName" : "Refrigerator XL", "avgRating" : 5, "price" : 900, "stock" : 15 }
{ "category" : "Electronics", "productName" : "Laptop Pro", "avgRating" : 4.5, "price" : 1200, "stock" : 50 }
>


 
