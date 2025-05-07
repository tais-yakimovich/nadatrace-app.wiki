## API Documentation

### Purpose
This API is used to retrieve product data from the NadaTrace store, such as titles, descriptions, prices, and images, to dynamically display compostable product information inside the app. It supports structured data retrieval through defined JSON paths and is managed within the app's API configuration interface.

---

### API Endpoints

| Endpoint URL                                                                 | Method | Description                              |
|------------------------------------------------------------------------------|--------|------------------------------------------|
| `https://nadatrace.co/products/compostable-sandwich-bag.js`                 | GET    | Retrieves product data for a single item |

---

### Request and Response Formats

**Request Format:**

- **Method:** `GET`
- **Headers:** None required
- **Query Params:**  
  - `product-name` (Optional): Used for dynamic retrieval if multiple product endpoints are implemented.
  
**Sample Request:**
```http
GET https://nadatrace.co/products/compostable-sandwich-bag.js

### Request and Response Formats

**Request Format:**

- **Method:** `GET`
- **Headers:** None required
- **Query Params:**  
  - `product-name` (Optional): Used for dynamic retrieval if multiple product endpoints are implemented.
  
**Sample Request:**
```http
GET https://nadatrace.co/products/compostable-sandwich-bag.js
```

---

## Shopify Authentication API (Custom FlutterFlow Action)

### Purpose
This custom action enables email/password authentication with a Shopify store using the `shopify_flutter` package. It handles both account creation and sign-in, returning the customer access token on success.

---

### Action: `shopifyLoginAction`

**Function Signature:**
```dart
Future<String?> shopifyLoginAction(String email, String password)
```

