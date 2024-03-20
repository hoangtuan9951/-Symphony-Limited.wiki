1. **Endpoint**: `/v1/login`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
username   | String         | username | required
password   | String         | password | required

4. **Common params**: 

5. **Response**:
  - Success

```json
{
    "success": true,
    "token": string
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