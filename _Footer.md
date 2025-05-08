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
