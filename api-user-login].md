1. **Endpoint**: `/v1/login`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
user_name | string | user name | yes
password | string | password | yes

5. **Response**:
  - Success

```json
{
    "success": true,
    "token": string,
    "expiry_date": int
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