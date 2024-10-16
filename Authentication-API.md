# POST /api/login
**Request Header:**
```
Content-Type: application/json Authorization: Bearer your_access_token
```
**Request:**
```json
{
  "username": "user@example.com",
  "password": "password123"
}
```
**Response:**
```json
{
  "username": "user@example.com",
  "token": "your_jwt_token_here",
  "expiresIn": 3600
}
```
