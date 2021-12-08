# Initial Requirements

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




