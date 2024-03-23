1. **Endpoint**: `/v1/admin/entrence-exams-students/create`
2. **Method**: `POST`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
grade |int | grade | yes
student_id | int | student_id | yes
entrence_exam_id | int | entrence_exam_id | yes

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