1. **Endpoint**: `/v1/api/application/faqs`
2. **Method**: `GET`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
api_key   | String         | authorization | required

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
             "id": 1
             "question": "Co nen hoc aptech khong ?"
             "answer": "tat nhien roi"
             "active": "yes"
             "created_at": 1899980988
             "updated_at": 1899980988
        },
        {            
             "id": 2
             "question": "Co nen hoc aptech khong ?"
             "answer": "tat nhien roi"
             "active": "yes"
             "created_at": 1899980988
             "updated_at": 1899980988
        },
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