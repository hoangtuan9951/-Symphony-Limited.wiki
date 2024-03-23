1. **Endpoint**: `/v1/admin/user-contact/edit/{id}`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
status | string | status | yes

5. **Response**:
  - Success

```json
{
    "success": bool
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