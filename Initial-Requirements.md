

This repo will contain both the front-end and the api.

## API

The 2 main api resources are: `lists` and `items`.

### Nesting

I need to decide if I am going to nest my resources:

```
/lists/:list_id
/items/:item_id
```

or 

```
/lists/:list_id/items/:item_id
```

#### Retrieve Multiple List Items

If I want to get multiple list items:

```
/items?list_id=5&list_id=7&list_id=12
```

or 

```
/lists/5/items
/lists/7/items
/lists/12/items
```


I'm thinking that the first approach might be better since you can get multiple items from different lists in 1 request.



### Item Ranking

To do a batch item rank update, you could do a `PATCH` request to either `lists/:list_id` or `/items` with the partial `item_id` and `rank` fields in the request. Patch is good for this because in these type of requests you only need to provide a partial resource (the item's id and rank).

## Database

The primary keys for lists and items should both be GUID's.

### Tables

**Users**

* id
* email
* password
* created_on

**Lists**

* id
* name
* created_on
* user_id

**Items**

* id
* content
* created_on
* modified_on
* rank
* list_id
* completed





