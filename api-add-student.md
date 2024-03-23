1. **Endpoint**: `/v1/admin/student/add`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
username | string | username | yes
rollnumber | string | rollnumber | yes
email | string | email | yes

5. **Response**:
  - Success

```json
{
    "success": bool,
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