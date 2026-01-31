This REST endpoint supports POSTing of weekly prediction analytics CSV data to be used in Compass.  Compass will look for the most recently submitted file when it runs its import job (4am Pacific, Monday morning) and load predictions from that.  


POST /api/v1/analytics/predictions/

Request Header:

    Authorization: Token <token value>

Sample Request Body:
```
,system_key,student_no,uw_netid,yrq,course_code,pred
0,0000001,8123456,javerage  ,20252,TRAIN 100 A,False
1,0000002,1000002,jsmith    ,20252,BIOL 101 A,True
```
Note: Upload will fail validation if values for "uw_netid", "course_code", or "pred" are missing from any row.  It will also fail if there are no rows of data.

Response Codes:

201 - Upload passed validation and successfully saved

400 - Upload failed validation or was otherwise unreadable

401 - Unauthorized, missing or incorrect auth header


