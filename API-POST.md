# POST /api/{action}{Object}/
**Request Header:**
```
Content-Type: application/json Authorization: Bearer your_access_token
```
**Request:**
```json
{
  "...":"...."
}
```
**Response:**
 Success
```json
{
  "status": "Success",
  "data": {
    "...": "...",
  },
  "message": "...."
}
```
 Error
```json
{
  "status": "error",
  "message": "...."
}
```