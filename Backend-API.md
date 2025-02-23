
## **Get the Current User**
 **Returns the information about the currently logged-in user.**

### **Request**
**Require Authentication:** `false`

**Method:** `GET`  
**Route Path:** `/api/session`  
**Body:** `None`

### **Successful Response when a user is logged in**
**Status Code:** `200 OK`

**Headers:**
```
Content-Type: application/json
```
**Body:**
```json
{
  "user": {
    "id": 1,
    "username": "JohnDoe",
    "email": "johndoe@example.com"
  }
}
```

### **Successful Response when no user is logged in**
**Status Code:** `200 OK`

**Headers:**
```
Content-Type: application/json
```
**Body:**
```json
{
  "user": null
}
```

---

## **Log In a User**
 **Logs in a user with valid credentials and returns their information along with a JWT token.**

### **Request**
**Require Authentication:** `false`

**Method:** `POST`  
**Route Path:** `/api/session`  

**Headers:**
```
Content-Type: application/json
```
**Body:**
```json
{
  "email": "johndoe@example.com",
  "password": "securepassword"
}
```

### **Successful Response**
**Status Code:** `200 OK`
**Headers:**
```
Content-Type: application/json
```
**Body:**
```json
{
  "token": "your-jwt-token-here",
  "user": {
    "id": 1,
    "username": "JohnDoe",
    "email": "johndoe@example.com"
  }
}
```

### **Error Response: Invalid Credentials**
**Status Code:** `401 Unauthorized`
**Body:**
```json
{
  "message": "Invalid credentials"
}
```

---

## **Tarantula Collection**
### **Get All Tarantulas**
**Method:** `GET`  
**Route:** `/api/tarantulas`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "tarantulas": [
    {
      "id": 1,
      "name": "Brachypelma Smithi",
      "species": "Mexican Red Knee",
      "age": 3,
      "description": "A beautiful and docile tarantula."
    }
  ]
}
```

---

### **Add a New Tarantula**
 **Adds a new tarantula to the user's collection.**

### **Request**
**Require Authentication:** `true`

**Method:** `POST`  
**Route Path:** `/api/tarantulas`  

**Headers:**
```
Content-Type: application/json
```
**Body:**
```json
{
  "name": "Brachypelma Smithi",
  "species": "Mexican Red Knee",
  "age": 3,
  "description": "A beautiful and docile tarantula."
}
```

### **Successful Response**
**Status Code:** `201 Created`
**Body:**
```json
{
  "message": "Tarantula added successfully!"
}
```
---

### **Update Tarantula Details**
**Method:** `PUT`  
**Route:** `/api/tarantulas/:id`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "name": "Updated Name",
  "species": "Updated Species",
  "age": 4,
  "description": "Updated description."
}
```

**Response (200 OK):**
```json
{
  "message": "Tarantula updated successfully!"
}
```

---

### **Delete a Tarantula**
**Method:** `DELETE`  
**Route:** `/api/tarantulas/:id`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "message": "Tarantula deleted successfully!"
}
```
---

## **Forums**

### **Get All Forum Posts**
**Method:** `GET`  
**Route:** `/api/forum/posts`

**Response (200 OK):**
```json
{
  "forumPosts": [
    {
      "id": 1,
      "userId": 2,
      "title": "Best Tarantula for Beginners?",
      "content": "Looking for recommendations on beginner-friendly tarantulas.",
      "createdAt": "2025-02-19T12:00:00Z",
      "updatedAt": "2025-02-19T12:00:00Z"
    }
  ]
}
```

---

### **Create a Forum Post**
**Method:** `POST`  
**Route:** `/api/forum/posts`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Best Tarantula for Beginners?",
  "content": "Looking for recommendations on beginner-friendly tarantulas."
}
```

**Response (201 Created):**
```json
{
  "message": "Forum post created successfully!"
}
```

---

### **Update a Forum Post**
**Method:** `PUT`  
**Route:** `/api/forum/posts/:id`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "title": "Updated Title",
  "content": "Updated content."
}
```

**Response (200 OK):**
```json
{
  "message": "Forum post updated successfully!"
}
```

---

### **Delete a Forum Post**
**Method:** `DELETE`  
**Route:** `/api/forum/posts/:id`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "message": "Forum post deleted successfully!"
}
```
---

## **Favorites**

### **Get Favorite Tarantulas**
**Method:** `GET`  
**Route:** `/api/favorites`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "favorites": [
    {
      "id": 1,
      "userId": 1,
      "tarantulaId": 2,
      "tarantula": {
        "name": "Brachypelma Smithi",
        "species": "Mexican Red Knee",
        "age": 3,
        "description": "A beautiful and docile tarantula."
      }
    }
  ]
}
```

---

### **Add a Tarantula to Favorites**
**Method:** `POST`  
**Route:** `/api/favorites`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "tarantula_id": 2
}
```

**Response (201 Created):**
```json
{
  "message": "Tarantula added to favorites successfully!"
}
```

---

### **Remove a Tarantula from Favorites**
**Method:** `DELETE`  
**Route:** `/api/favorites/:tarantula_id`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "message": "Tarantula removed from favorites successfully!"
}
```

---

## **Tags for Forums**

### **Get All Tags**

**Method:** `GET`  
**Route:** `/api/tags`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "tags": [
    {
      "id": 1,
      "name": "Beginner"
    }
  ]
}
```

---

### **Add a Tag to a Forum Post**

**Method:** `POST`  
**Route:** `/api/forum/posts/:post_id/tags`

**Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "tag_id": 1
}
```

**Response (201 Created):**
```json
{
  "message": "Tag added to post successfully!"
}
```

---

### **Remove a Tag from a Forum Post**

**Method:** `DELETE`  
**Route:** `/api/forum/posts/:post_id/tags/:tag_id`

**Headers:**
```
Content-Type: application/json
```

**Response (200 OK):**
```json
{
  "message": "Tag removed from post successfully!"
}
```
