1. **Endpoint**: `/v1/admin/about/create`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
 description | string | description | yes
image_background | string | image_background | yes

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