1. **Endpoint**: `/v1/admin/entrence-exams-students/edit/{id}`
2. **Method**: `GET`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
grade |int | grade | no

5. **Response**:
  - Success

```json
[{
    "id": int,
    "student_id":int,
    "entrence_exam_id": string,
    "grade": int,
    "admin_id": int,
    "created_at": int,
    "updated_at": int
}]
 ```

 - Error:

```json
"error": {
  "code": "Integer",
  "message": "String",
  "errors" : []
}
```