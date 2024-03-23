1. **Endpoint**: `/v1/admin/contact/create`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
email | string | email | no |
address | string  | address | no
hotline | string | hotline | no
 
5. **Response**:
  - Success

```json
{
    "success": true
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