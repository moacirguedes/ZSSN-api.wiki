# Infected Survivor

* If you attempt to do any of the requests below and the survivor is infected, the request will fail and return

```
{
    "data": "This survivor is flagged as infected"
}
```

# Survivors

## Create a new survivor [POST /v1/survivors]
* Survivor parameters
  * **name**: string, required
  * **age**: integer, required
  * **gender**: string, required, accepts only ['male',  'female',  'other']
  * **latitude**: float, optional
  * **longitude**: float, optional
  * **item_attributes**: array of items, optional
* Items parameters
  * **name**: string, required, accepts only ['water', 'food', 'medication', 'ammunition']
 
* Request type: application/json
```
{
	"name":"Norberto",
	"age": 17,
	"gender": "male",
	"latitude": -25.395061,
	"longitude": -51.461880,
	"item_attributes": [
		{"name":"water"},
                {"name":"food"},
                {"name":"medication"},
                {"name":"ammunition"}
	]
}
```
* Response: 
  * Body:
   ```
  {
    "id": 8,
    "name": "Norberto",
    "age": 17,
    "gender": "male",
    "latitude": -25.395061,
    "longitude": -51.46188,
    "infected": false,
    "created_at": "2019-09-02T18:23:21.880Z",
    "updated_at": "2019-09-02T18:23:21.880Z",
    "item": [
        {
            "id": 8,
            "name": "water",
            "survivor_id": 8,
            "created_at": "2019-09-02T18:23:21.881Z",
            "updated_at": "2019-09-02T18:23:21.881Z",
            "value": 4
        },
        {
            "id": 9,
            "name": "food",
            "survivor_id": 8,
            "created_at": "2019-09-02T18:23:21.882Z",
            "updated_at": "2019-09-02T18:23:21.882Z",
            "value": 3
        },
        {
            "id": 10,
            "name": "medication",
            "survivor_id": 8,
            "created_at": "2019-09-02T18:23:21.883Z",
            "updated_at": "2019-09-02T18:23:21.883Z",
            "value": 2
        },
        {
            "id": 11,
            "name": "ammunition",
            "survivor_id": 8,
            "created_at": "2019-09-02T18:23:21.884Z",
            "updated_at": "2019-09-02T18:23:21.884Z",
            "value": 1
        }
    ]
  }
  ```

## Show all survivors [GET /v1/survivors] or just one [GET /v1/survivors/:id]

## Update a survivor [PUT/PATCH /v1/survivors/:id]

* Accepts all survivors parameters except item_attributes

* Request type: application/json
```
{
	"latitude": -25.395061,
	"longitude": -51.461880
}
```

* Response: 
  * Body:
   ```
   {
    "infected": false,
    "id": 1,
    "latitude": -25.395061,
    "longitude": -51.46188,
    "name": "Godofredo",
    "age": 11,
    "gender": "other",
    "created_at": "2019-09-02T07:00:00.288Z",
    "updated_at": "2019-09-02T18:51:33.628Z"
  }
  ```

## Delete a survivor [DELETE /v1/survivors/:id]

# Items 

## Get all items from a survivor [GET /v1/survivors/:survivor_id/items] or a single one [GET /v1/survivors/:survivor_id/items/:id]

* Response: 
  * Body:
   ```
   [
    {
        "id": 8,
        "name": "water",
        "survivor_id": 8,
        "created_at": "2019-09-02T18:23:21.881Z",
        "updated_at": "2019-09-02T18:23:21.881Z"
    },
    {
        "id": 9,
        "name": "food",
        "survivor_id": 8,
        "created_at": "2019-09-02T18:23:21.882Z",
        "updated_at": "2019-09-02T18:23:21.882Z"
    },
    {
        "id": 10,
        "name": "medication",
        "survivor_id": 8,
        "created_at": "2019-09-02T18:23:21.883Z",
        "updated_at": "2019-09-02T18:23:21.883Z"
    },
    {
        "id": 11,
        "name": "ammunition",
        "survivor_id": 8,
        "created_at": "2019-09-02T18:23:21.884Z",
        "updated_at": "2019-09-02T18:23:21.884Z"
    }
  ]
  ```

## Trade items between two survivors [POST /v1/items/trade]

* Parameters: 

  * **first_survivor**: id of the first survivor 
  * **second_survivor**: id of the second survivor 
  * **first_survivor_items**: array of ids of items from the first survivor 
  * **second_survivor_items**: array of ids of items from the second survivor 

* Request type: application/json
```
{
	"first_survivor": 9,
	"second_survivor": 10,
	"first_survivor_items": [
		14
	],
	"second_survivor_items": [
		18
	]
}
```

* Response: 
  * Body:
   ```
  {
    "data": "Sucessfull trade"
  }
  ```

# Reports

## Report a infected survivor [POST /v1/survivors/:survivor_id/reports]

* Parameters: 

  * **survivor_id**: id of the survivor who is going to be reported
  * **reporter_survivor_id**: id of the survivor who is reporting

* Request type: application/json
```
{
	"reporter_survivor_id": 1,
}
```

* Response: 
  * Body:
   ```
   {
    "id": 4,
    "reporter_survivor_id": 1,
    "survivor_id": 8,
    "created_at": "2019-09-02T19:16:12.183Z",
    "updated_at": "2019-09-02T19:16:12.183Z"
  }
  ```

## Get all reports from a survivor [GET /v1/survivors/:survivor_id/reports] or a single one [GET /v1/survivors/:survivor_id/reports/:id]

## Percentage of infected survivors [GET /v1/reports/infected] 

* Response: 
```
{
    "data": "14.29% of the survivors are infected"
}
```

## Percentage of non-infected survivors [GET /v1/reports/non_infected] 

* Response: 
```
{
    "data": "85.71% of the survivors aren't infected"
}
```

## Average amount of each kind of resource by survivor [GET /v1/reports/survivors_inventory] 

* Response: 
```
{
    "data": {
        "water_per_survivor": 0.29,
        "food_per_survivor": 0.86,
        "medication_per_survivor": 0.14,
        "ammunition_per_survivor": 0.29
    }
}
```

## Points lost because of infected survivor [GET /v1/reports/points_lost] 

* Response: 
```
{
    "data": "3 points lost to infected survivors"
}
```
