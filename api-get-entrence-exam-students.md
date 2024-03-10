1. **Endpoint**: `/v1/detail-entrence-exam`
2. **Method**: `GET`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
roll_number | string | roll number | yes

5. **Response**:
  - Success

```json
{
    "success": true,
    "id": 1,
    "student_id": 1,
    "entrence_exam_id": "1",
    "grade": "C2305L",
    "admin_id": 1,
    "student": {
      "id": 1
      "username": "user_name",
      "roll_number": "rollnumber",
      "email": "email@gmail.com"
    },
    "entrence_exam": {
      "id": 1,
      "name": "exam 1",
      "start_time": 1899980988,
      "created_at": 1899980988
      "updated_at": 1899980988
    },
      "created_at": 1899980988
      "updated_at": 1899980988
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