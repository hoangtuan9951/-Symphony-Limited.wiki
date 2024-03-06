1. **Endpoint**: `/v1/vouchershop/api/vouchers/type`
2. **Method**: `GET`
3. **Headers**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
authorization   | String         | Bearer authorization | required

4. **Common params**: 

Field            | Data type     | Description | Validate
---------------- | ------------- | ------------|---------
ts | int | current timestamp | required
package_type | string | `voucher` | required


5. **Response**:
  - Success

```json
{
    "success": true,
    "total": 1,
    "data": [
        {
            "id": 2,
            "name": "Kho voucher giải trí",
            "hash": "5a2b0e9e7cffdddfb0816172344fb54100c1dbc7149ec02d6d28d4abe0623492"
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