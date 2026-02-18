# Search endpoint structure


> [!WARNING]
> Structures defined below are not complete, but rather merely a suggested dynamic structure where more keys will be added to 'params' and upstream content.

## Downstream structure

```JSON
{
  "user_id": "string",
  "query": "string",
  "metadata": {
    "name": "string",
    "author": "string",
    "created_before": "string",
    "created_after": "string",
    "edited_before": "string",
    "edited_after": "string",
  }
}
```

## Upstream structure

```JSON
[
  {
    "content": "string",
    "metadata": {
      "name": "<string>",
      "author": "<string>",
      "created_date": "<string>",
      "last_edit_date": "<string>",
    }
  }
]
```
