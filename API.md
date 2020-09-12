# 공동
## Root endpoint
Api root endpoint is `host/api`. For example (not a real endpoint),
```
https://www.zettelzettel.zz/api
```

## Response format

### On Error
When http status is 4xx or 5xx
```json
{
  "msg": "Error message"
}
```

or detail may be included:
```json
{
  "msg": "Error message",
  "errors": [
    {
      
    }
  ]
}
```

## Types
### Zettel

## 기타
날짜/시간은 ISO 8601 format으로 보낸다:
```
YYYY-MM-DDTHH:MM:SSZ
```
# User
## Get current user info
```GET /user/mine```

`200 OK`
```json
{
  
}
```

`401 Unauthorized`
```json
```

# Zettel
## Read
### zettels
`GET /zettels`
| Name | Type | Description |
| --- | --- | --- |
| sadf | asdf | |

#### Parameters

#### Response


### one zettel
```GET /zettel/:zettel_id```
`zettel_id` is a number or an uuid

| Name | Type | Description |
| --- | --- | --- |
| sadf | asdf | |

## Create
```POST /zettel/```

## Delete
```DELETE /zettel/:zettel_id```

## Edit
```PUT /zettel/:zettel_id```

## Edit
```PATCH /zettel/:zettel_id```