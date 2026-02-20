This REST endpoint supports POSTing of weekly prediction analytics JSON data to be used in Compass.  Compass will look for the most recently submitted file when it runs its import job (4am Pacific, Monday morning) and load predictions from that.  


POST /api/v1/analytics/predictions/

Request Header:

    Authorization: Token <token value>
    Content-Type: application/json

Sample Request Body:
```
{
    "body": [
        {
            "": "0",
            "system_key": "12345",
            "student_no": "54321",
            "uw_netid": "netid123",
            "yrq": "20261",
            "course_code": "MATH 101 A",
            "pred": "False"
        },

    ]
}
```
Note: Upload will fail validation if values for "uw_netid", "course_code", or "pred" are missing/

201 - Upload passed validation and successfully saved

400 - Upload failed validation or was otherwise unreadable

401 - Unauthorized, missing or incorrect auth header


