# API Documentation

## Endpoints

### **GET** `/api/articles`
- **Description**: Fetch all articles.
- **Parameters**:
  - `status` (optional): Filter articles by status (`pending`, `approved`, `rejected`).
- **Response**:
  ```json
  [
    {
      "id": "123",
      "title": "Example Article",
      "status": "approved"
    }
  ]
