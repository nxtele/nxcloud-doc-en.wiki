# Initialize Journey Token
Get Zalo Journey Token through API

- URL：`https://api.nxcloud.com/v1/zalo/initJourneyToken`
- Method：`POST`
- Content-Type：`application/json`
- Authentication required：`Yes`

## Authentication Mechanism

Please refer to the authentication rules at the specified address：[[The API interface invocation conventions]](https://github.com/nxtele/http-api-document/wiki/API%E6%8E%A5%E5%8F%A3%E8%B0%83%E7%94%A8%E7%BA%A6%E5%AE%9A)

### Parameters Header：

| **Parameter** | **Datatype** | **Mandatory** | **Example Value**               | **Description**                                                 |
| ------------ | ------------ | ------------ | -------------------------------- | ------------------------------------------------------------ |
| accessKey    | String       | yes           | fme2na3kdi3ki                    | User identity identifier                                                 |
| ts           | String       | yes          | 1655710885431                    | The current timestamp of the request (units: milliseconds). The NXCLOUD server allows a maximum time deviation of 60 seconds for client requests |
| bizType      | String       | yes           | 9                                | The Zalo business type, set to a fixed value“9”                      |
| action       | String       | yes           | mt                               | Send Zalo ZNS request，set to a fixed value“mt”                     |
| sign         | String       | yes           | 6e9506557d1f289501d333ee2c365826 | The API input parameter signature，[Signature algorithm](API%20auth%20basics.pdf) |

### Receipt Parameters
- body parameters:

Parameter | Datatype | Mandatory | Example Value | Description
-- | -- | -- | -- | --
appkey | String | yes | pem28kje | Application appkey
phone | String | yes | 86158xxxx1795 | The Zalo phone number of the message recipient must include the country code. For example, 86158xxxx1795
tokenType | String | yes | token_logistics_7 | Journey Token Type: <br> **token_logistics_7**<br>**token_logistics_30**<br>**token_coach_bus_7**<br>**token_coach_bus_30** 

### Receipt Examples

```json
{
    "appkey": "cWF32dfsa",
    "phone": "848xxxx1795",
    "tokenType": "token_logistics_7"
}
```

## Example Respond

### Successful Example
```json
{
    "code": 0,
    "message": "Success",
    "data": {
        "journeyId": "1257624175686111232",
        "token": "HmXFqeO5jM1Mw96XuhlVwR1uQQQAxvu8faW8LtTFhXaHuDrywWweA9Zt5bmFCy0JZOMG_2uo3ZWdRDS1rBeJ7NnOZgiLtw78NzDehSkeEyWJCETRMvHCF-8PVSI16UjNuEMVkAkP21p-xCcMcba7l74cJuouUgZlyW1sMIx1Dm6yu6aKswXaeG3zSCb5mYwJb-AZvxsFd8U1BJhmNQYKPe78TyRz5NphTrX-bI8wF5bOpYDxv4DmkcDDgABP6n6E"
    }
}
```

### Failure Example
```json
{
    "code": -1,
    "message": "Failure",
    "traceId": "77f8709b545f4fee93fd7f098be9df04"
}
```
<a name="xymsm"></a>

## Status code description

Code | Message | Description
-- | -- | --
0 | Success | 
-1 | Failure | Please contact technical personnel to troubleshoot the issue.