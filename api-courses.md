1. **Endpoint**: `/v1/admin/courses`
2. **Method**: `GET`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required
token | String | token | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------


5. **Response**:
  - Success

```json
{
    "success": true,
    "total": 1,
    "data": [
        {            
            "id": 2,
            "name": "Khoá học 1",
            "code": "KHOAHOC1",
            "amount": 14000,
            "discount": "10.0",
            "slug": "KHOA_HOC_1",
            "image": "https:/anhkhoahoc1",
            "description": "mo ta ve khoa hoc 1",
            "start_time": 18099454243,
            "end_time":1809945424,
            "active":  "yes",
            "modules": [
               { 
                   "id": 1,
                    "course_id": "1",
                    "module_name": "module name"
                    "amount": 120000,
                    "active": "yes",
                    "updated_at": 18099454243,
                    "created_at":  18099454243
                },
                { 
                   "id": 1,
                    "course_id": "1",
                    "module_name": "module name"
                    "amount": 120000,
                    "active": "yes",
                    "updated_at": 18099454243,
                    "created_at":  18099454243
                },
                { 
                   "id": 1,
                    "course_id": "1",
                    "module_name": "module name"
                    "amount": 120000,
                    "active": "yes",
                    "updated_at": 18099454243,
                    "created_at":  18099454243
                }
            ],
            "updated_at": 18099454243,
            "created_at": 18099454243
        }
    ]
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