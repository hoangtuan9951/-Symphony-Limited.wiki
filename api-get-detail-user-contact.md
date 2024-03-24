1. **Endpoint**: `/v1/admin/user-contact/{id}`
2. **Method**: `GET`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------


5. **Response**:
  - Success

```json
{
    "id": int
    "name": string,
    "email": string,
    "phone_number": string,
    "message": string,
    "status": string,
    "created_at": int,
    "updated_at": int
}
 ```

 - Error:

```json
"error": {
  "code": "Integer",
  "message": "String",
  "errors" : []
}
```