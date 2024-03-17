1. **Endpoint**: `/v1/logout`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token   | String         | token | required

4. **Common params**: 

5. **Response**:
  - Success

```json
{
    "success": true,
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