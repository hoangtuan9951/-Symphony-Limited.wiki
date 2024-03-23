1. **Endpoint**: `/v1/entrence-exams/edit/{id}`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
name | string | name | no
start_time | int | start time | no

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