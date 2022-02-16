# Object Model:
# (note: to be consistent with type restriction given by Typescript, both float and integers will be represented as "Number")
## Customer:
```
{ 
   “id” : ObjectId,
   “username” : String, 
   “password” : String, // Salted, Hashed Password., 
   “full_name” : String, 
   “addresses”: [String]
}
```


## Employee:
```
{ 
   “id” : ObjectId,
   “username” : String, 
   “password” : String, // Salted, Hashed Password.
   “full_name” : String, 
   “position” : String
}
```
## Drones:
```
{
   “id” : ObjectId
   “orders” : [order_id: ObjectId] // Reference to other ORDER objects
   “battery” : number // Out of 1.0
   “status” : ?String // Could also be an enumerated type, with statuses ranging between “recharging”, “delivering”, “returning”, etc.
}
```
## Donut:
```
{
   “id”: ObjectId,
   “name” :  String, 
   “description”: String, 
   “image” : String, // path to donut images saved
   “price”: number, 
   “quantity”: number, //  number of donuts in inventory

}
```


## Order:
```
{
   “id” : ObjectId,
   “customer_id” : ObjectId,
   “donuts” : [
	{
	   “donut_id”: ObjectId, // Reference refers to donut objects
           “quantity”: Integer// integer represents the quantity of donuts that is been ordered

        }
   ]
   “cost” : Number,
   “drone_id” : ObjectId,
   “time_placed” : Date,
   “time_picked” : Date,
   “time_delivered” : Date,
}
```
## Feedback:
```
{
   “customer_id” : ObjectId,
   “order_id” : ObjectId,
   “rating” : number, // out of 5
   “feedback” : String 
}
```


# Examples:
## Customer
```
{
   “Id”: “3”,
   “username” : “butt”, 
   “password” : “735ed12abec12bdcb42b”, 
   “full_name” : “Rick Sanchez”, 
   “addresses” : [“5000 Forbes”]
}
```

## Employee
```
{
   “Id”: “620c6c994ba8a27efe4bb60a”,
   “username” : “butt”, 
   “password” : “735ed12abec12bdcb42b”, 
   “full_name” : “Rick Sanchez”, 
   “position” : “Manager”
}
```

## Donut
```
{
   “id” : “620c6c994ba8a27efe4bb60b”,
   “Name”: “Strawberry Glazed Donut”,
   “Description”: “a very tasty donut glazed with strawberry-flavored icing. Made with REAL strawberries!”,
   “Image”: “/image/strawberry_glazed_donut.jpg”,
   “price”: 3.45
   “quantity”: 4
}
```

## Drones
```
{
	“id” : “620c6c9a4f73e8905b28ea76”
	“orders” : [“620c6c9a4f73e8905b28ea77”, “620c6c9a4f73e8905b28ea71”]
	“battery” : 0.12
	“status” : “recharging”
}
```

## Order:
```
{
   “id” : “620c6c9a4f73e8905b28ea6e”
   “customer_id” : “620c6c9a4f73e8905b28ea6f”,
   “donuts” : [
	{
	   “donut_id”: “620c6c99e5c7fe696fc093a8”,
           “quantity”: 1
        }
   ]
   “cost” : 3.45,
   “drone_id” : “620c6c99e5c7fe696fc09578”,
   “time_placed” : 2022-02-09 10:30:30,
   “time_picked” : 2022-02-09 10:49:30,
   “time_delivered” : 2022-02-09 11:00:00
}
```
## Feedback:
```
{
   “customer_id” : “620c6c99e5c7ad696fc093a8”,
   “order_id” : “617c6c99e5c7fe696fc093a8”,
   “rating” : 4,
   “feedback” : “Was amazing. Will order again. Maybe.”
}
```

