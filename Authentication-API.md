# POST /api/register
**Request Header:**
```
Content-Type: application/json
```
**Request:**
```json
{
  "email": "user@example.com",
  "username": "user@example.com",
  "password": "password123"
}
```
**Response:**
```json
{
  "status": "success",
  "data": {
    "username": "user@example.com"
  },
  "message": "Register success!"
}
```

# POST /api/login
**Request Header:**
```
Content-Type: application/json
```
**Request:**
```json
{
  "username": "user@example.com",
  "password": "password123"
}
```
**Response:**
#### Success
```json
{
  "status": "success",
  "data": {
    "username": "user@example.com",
    "token": "your_jwt_token_here",
    "expiresIn": 3600,
    "roles": [
      "user or admin..."
    ]
  },
  "message": "Login success!"
}
```
### Error
```json
{
  "status": "error",
  "message": "...."
}
```