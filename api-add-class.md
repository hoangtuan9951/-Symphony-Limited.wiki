1. **Endpoint**: `/v1/admin/classes`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
name | string | name | yes
amount | int | amount | yes
start_time | int  | start time | yes

5. **Response**:
  - Success

```json
{
    "id": int,
    "name": string,
    "amount": string,
    "course": string,
    "start_time": int,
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