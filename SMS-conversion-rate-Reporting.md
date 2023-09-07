**Brief Description：** 

- SMS conversion rate Reporting

** API url：** 
- ` http://api2.nxcloud.com/api/smsdr/conversion `
  
**Request Method：**
- GET 
- Request Example：
![postman examples](https://github.com/nxtele/http-api-document/blob/main/shortLink.jpg)

**Parameters：** 

|Parameters Name|Required|Type|Description|
|:----    |:---|:----- |-----   |
|messageid |Yes  |string |SMS MessageID   |
|phone |No  |string | Phone Number |
|status     |No  |string | 10 or empty / null for successful conversion(Other value for no conversion )    |

 **User Return Value**  
Successful return ：success  
Other：fail

 **Remarks** 

- If not pass status value, will be treat as successful conversion