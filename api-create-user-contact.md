1. **Endpoint**: `/v1/api/application/user-contact/create`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
email | string | email | yes
name | string | name | yes
phone_number | string | phone number | no
message | string | message| yes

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