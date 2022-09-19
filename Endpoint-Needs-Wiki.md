## Return Wrapper
| Parameter | Value/Type |
| ------------- | ------------- |
| Status | HttpStatus |
| Response | HttpResponse |
| Message | string |
| Total | int |
| Data | Entity |

## /User

### [POST] /User/Login

#### Body (JSON)

| Parameter | Type |
| ------------- | ------------- |
| email | string(255) |
| password | string(255) |

#### Return (JSON with Wrapper)

| Parameter | Type |
| ------------- | ------------- |
| IdUser | int |
| email | string(255) |
| fullName | string(255) |
| createdAt | DateTime |
| modifiedAt | DateTime |

### [GET] /User/GetById/{id}

#### Return (JSON with Wrapper)

| Parameter | Type |
| ------------- | ------------- |
| IdUser | int |
| email | string(255) |
| fullName | string(255) |
| createdAt | DateTime |
| modifiedAt | DateTime |

