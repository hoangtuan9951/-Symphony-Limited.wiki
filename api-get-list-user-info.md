1. **Endpoint**: `/v1/admin`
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
[
  {
    "success": true,
    "id": int,
    "user_name": string,
    "email": string,
    "role": string,
    "created_at": int,
    "updated_at:: int
  }
]
 ```

 - Error:

```json
"error": {
  "code": "Integer",
  "message": "String",
  "errors" : []
}
```