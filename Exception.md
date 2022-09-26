### The Response Format of The Exception.

```
{
  "statusCode": int,  
  "errorCode": string,  
  "message": string,
  "details": {
        "newOffer": {
           ....
        }
    },
  "traceId": string
}
```

### Status Codes

| HTTP Code | Description |
| ------ | ------ |
| 200 | Successful HTTP request. The response depends on the requested data.|
| 400 | The server cannot process the request. The reason might be the incorrect syntax, invalid request, etc.|
| 401 | The authentication has failed. |
| 403 | The request is valid, but the server refuses the action. The user might not have the necessary permissions for a resource or may need an account of some sort. |
| 500 | Unexpected condition occurred. |
| 503 | Server Unavailable. |

### Error Codes

| Error Code| Message | Description | 
| ------ | ------ | ------ |
| A001 | Unauthorized | login or refreshToken failed. |
| A002 | Member not found | The system can not find the member information. |
| A003 | Prohibited Visit | User can not visit. |
| E001 | Internal Server Error | The server encountered an unexpected condition that prevented it from fulfilling the request. |
| E002 | Invalid parameter input | The parameter input is invalid or not support. |
| E003 | Invalid OData query attributes | The Odata query attributes are invalid or not support. |
| E004 | ClientIP Is Invalid | The customer ip is invalid or not support. |
| E005 | Invalid Accept-Encoding | The encoding compression format is invalid. |
| E006 | Unauthorized vendor | The vendor is unauthorized. |
| E007 | Streaming Temporarily Closed| The streaming is temporarily closed. |
| E008 | Invalid Operation| The operation is invalid. |
| UM99 | System is under maintenance | System is under maintenance.|
