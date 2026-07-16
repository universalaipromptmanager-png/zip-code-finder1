# CodeFinder API Documentation

## Base URL
```
http://localhost:5000/api
```

## Authentication

Use Bearer token in Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

## ZIP Code Endpoints

### Get All ZIP Codes
```http
GET /zipcodes?page=1&limit=20&search=query
```

**Response:**
```json
{
  "success": true,
  "total": 164836,
  "page": 1,
  "pages": 8242,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "zipCode": "500002",
      "city": "Hyderabad",
      "state": "Telangana",
      "country": "India"
    }
  ]
}
```

### Get Specific ZIP Code
```http
GET /zipcodes/500002
```

### Search Autocomplete
```http
GET /search/autocomplete?q=500
```

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "zipCode": "500002",
      "city": "Hyderabad",
      "state": "Telangana"
    }
  ]
}
```

### Advanced Search
```http
POST /search/advanced
Content-Type: application/json

{
  "zipCode": "500",
  "city": "Hyderabad",
  "state": "Telangana",
  "country": "India"
}
```

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "message": "All fields are required"
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "message": "No token provided"
}
```

### 404 Not Found
```json
{
  "success": false,
  "message": "ZIP code not found"
}
```

### 500 Server Error
```json
{
  "success": false,
  "message": "Internal Server Error"
}
```

## Rate Limiting

- Limit: 100 requests per 15 minutes per IP
- Headers returned: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

## Example Requests

### cURL
```bash
# Search ZIP code
curl "http://localhost:5000/api/zipcodes/500002"

# Autocomplete
curl "http://localhost:5000/api/search/autocomplete?q=500"

# Advanced search
curl -X POST http://localhost:5000/api/search/advanced \
  -H "Content-Type: application/json" \
  -d '{
    "city": "Hyderabad",
    "state": "Telangana"
  }'
```

### JavaScript Fetch
```javascript
// Search ZIP code
const response = await fetch('http://localhost:5000/api/zipcodes/500002');
const data = await response.json();
console.log(data);
```
