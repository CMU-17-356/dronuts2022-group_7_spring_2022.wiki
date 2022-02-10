# Object Model:
## Customer:
```
{ 
   “id” : String,
   “username” : String, 
   “password” : String, // Salted, Hashed Password., 
   “full_name” : String, 
   “addresses”: [String]
}
```


## Employee:
```
{ 
   “id” : String,
   “username” : String, 
   “password” : String, // Salted, Hashed Password.,
   “employee_id”: String, // a unique identifier of a donut
   “full_name” : String, 
   “position” : String
}
```
## Drones:
```
{
   “id” : String
   “orders” : [String] // Reference to other ORDER objects
   “battery” : Float // Out of 1.0
   “status” : ?String // Could also be an enumerated type, with statuses ranging between “recharging”, “delivering”, “returning”, etc.
}
```
## Donut:
```
{
   “id”: string,
   “name” :  String, 
   “description”: String, 
   “image” : String, // path to donut images saved
   “price”: float, 
   “quantity”: Integer, //  number of donuts in inventory

}
```


## Order:
```
{
   “id” : String
   “customer_id” : String,
   “donuts” : [
	{
	   “donut_id”: String, // String refers to donut objects
           “quantity”: Integer// integer represents the quantity of donuts that is been ordered

        }
   ]
   “cost” : float,
   “drone_id” : String,
   “time_placed” : Datetime,
   “time_picked” : Datetime,
   “time_delivered” : Datetime,
}
```
## Feedback:
```
{
   “customer_id” : String,
   “order_id” : String,
   “rating” : float, // out of 5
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
   “Id”: “6”,
   “username” : “butt”, 
   “password” : “735ed12abec12bdcb42b”, 
   “employee_id”: “123”,
   “full_name” : “Rick Sanchez”, 
   “position” : “Manager”
}
```

## Donut
```
{
   “id” : “3”,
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
	“id” : “1”
	“orders” : [“1”, “3”]
	“battery” : 0.12
	“status” : “recharging”
}
```

## Order:
```
{
   “id” : “1”
   “customer_id” : “1”,
   “donuts” : [
	{
	   “donut_id”: “3”,
           “quantity”: 1

        }
   ]
   “cost” : 3.45,
   “drone_id” : “1”,
   “time_placed” : 2022-02-09 10:30:30,
   “time_picked” : 2022-02-09 10:49:30,
   “time_delivered” : 2022-02-09 11:00:00
}
```
## Feedback:
```
{
   “customer_id” : “1”,
   “order_id” : “1”,
   “rating” : 4
   “feedback” : “Was amazing. Will order again. Maybe.”
}
```

