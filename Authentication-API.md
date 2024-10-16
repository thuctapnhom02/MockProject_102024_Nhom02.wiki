### POST `/api/login`

**Mô tả**: API này được sử dụng để đăng nhập người dùng vào hệ thống. Sau khi xác thực thông tin đăng nhập, API sẽ trả về một mã thông báo (JWT) và thời gian hết hạn.

#### Yêu cầu:
- **Method**: `POST`
- **Endpoint**: `/api/login`
- **Content-Type**: `application/json`

#### Test:
**Response:**

- **Thành công**:
  - **Status code**: `200 OK`
  
  ```json
  {
    "token": "jwt-token-here",
    "expires_in": 3600
  }