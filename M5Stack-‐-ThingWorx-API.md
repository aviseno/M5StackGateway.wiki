# M5Stack - ThingWorx API
_12 October 2022_

**_Notes_**
* Every HTTP Request in ThingWorx only used POST Method
* For testing purpose in ITG server, it is required to use the application key in the request’s headers

## Get Printer List
Get printer data from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinterList]()
### Response: 
A JSON object containing the following fields:
* Key - Options
* Data Type - JSON Array
* Value - List of all Printer Name

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinterList

Headers: 
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "options": [
    "MST-T1-001",
    "MST-T1-002",
    "MST-T1-003",
    "MST-T1-004",
    "MST-T1-005",
    "MST-T1-006"
    ]
}
```

## Get Available Printer List
Get available printer from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinterListAvailable]()
### Response: 
A JSON object containing the following fields:
* Key - Options
* Data Type - JSON Array
* Value - List of available Printer name

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinterListAvailable
Headers: 
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "options": [
    "MST-T1-007",
    "MST-T1-008",
    "MST-T1-009",
    "MST-T1-010",
    "MST-T1-011"
    ]
}
```

## Get Bay No List
Get all bay from ThingWorx application and Database
### Request:
/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetBayNoList
A JSON object containing the following fields:
* Key - Options
* Data Type - JSON Array
* Value - 	List of all bay name

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetBayNoList
Headers: 
    {
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
    }
Response: 
{
    "options": [
    "Bay 1",
    "Bay 2",
    "Bay 3",
    "Bay 4",
    "Bay 5"
    ]
}
```

### Get Operator/Employee List
Get all employee list from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetOperatorList]()
### Response: 
A JSON object containing the following fields:
* Key - name , id, Options
* Data Type - JSON Array
* Value -  List of all operator name,List of all operator ID, List of all operator ID

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetOperatorList
Headers: 
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body:
{
    "role": [
        "Technician",
        "Operator"
    ]
}
Response: 
{
    "name": [
        "Dineswaran",
        "Norasidah",
        "Zikri",
        "Shamyl",
        "Firdaus ",
        "Thaquif"
    ],
    "options": [
        "JBL005",
        "JBL006",
        "JBL007",
        "JBL008",
        "JBL009",
        "JBL010"
    ],
    "id": [
        "JBL005",
        "JBL006",
        "JBL007",
        "JBL008",
        "JBL009",
        "JBL010"
    ]
}
```

## Get Print Job List
Get all print job from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinterJobList]()
### Response: 
A JSON object containing the following fields:
* Key - jobID, Options
* Data Type - JSON Array
* Value - List of all print job ID,List of all print job ID

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinterJobList
Headers: {
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "jobID": [
    "T1001001P",
    "T1001002C",
    "T1001003C",
    "T1001004P",
    "T1002001P",
    "T1002002P",
    "T1002003C",
    "T1002004C",
    "T1003001C"
    ]
}
```

## Select Printer
Select printer ID to start the process and change the status to Running
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SelectPrinter]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
printer_id	String	MST name/id of the selected asset
```
### Response:
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SelectPrinter
Headers: 
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: 
{
    "printer_id": "MST-T1-010"
}

Response: 
{
    "dataShape": {
    "fieldDefinitions": {
    "result": {
        "name": "result",
        "description": "",
        "baseType": "STRING",
        "ordinal": 0,
        "aspects": {}
        }
    }
    },
    "rows": [
        {
            "result": "Success"
        }
    ]
}
```

## Select Bay No
Select bay number to start the process and change the assignment
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SelectPrinter]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
asset_name	String	MST name/id of the selected asset
bay_no	String	Selected Bay No
```

### Response: 
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SelectBayNo
Headers: 
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: 
{
    "asset_name": "MST-T1-010",
    "bay_no": "Bay 5"
}

Response: 
{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```

# Process Workflow

## Get Installation
Get stages of installation process and its percentage progress from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetInstallation]()
### Response: 
A JSON object containing the following fields:
* Key - percentage, stages
* Data Type - JSON Array
* Value - List of the percentage, List of stages

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetInstallation
Headers:
{
'content-type': 'application/json',
'accept': 'application/json',
'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: {
"percentage": 
    [
        25,
        25,
        25,
        25
    ],
"stages": 
    [
        "Stage 1",
        "Stage 2",
        "Stage 3",
        "Stage 4"
    ]
}
```

### Get Pre Diagnostic Test
Get stages of pre diagnostic test process and its percentage progress from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPreDiagnosticTest]()
### Response: 
A JSON object containing the following fields:
* Key - percentage, stages
* Data Type - JSON Array
* Value - List of the percentage, List of stages

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPreDiagnosticTest
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "percentage": 
    [
        10,
        20,
        15,
        20,
        10,
        25
    ],  
    "stages": 
    [
        "Stage 1",
        "Stage 2",
        "Stage 3",
        "Stage 4",
        "Stage 5",
        "Stage 6"
    ]
}
```

## Get Customer Startup
Get stages of customer startup process and its percentage progress from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetCustomerStartup]()
### Response: 
A JSON object containing the following fields:
* Key - percentage, stages
* Data Type - JSON Array
* Value - List of the percentage, List of stages

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetCustomerStartup
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "percentage": 
    [
        10,
        20,
        15,
        20,
        10,
        25
    ],  
    "stages": 
    [
        "Stage 1",
        "Stage 2",
        "Stage 3",
        "Stage 4",
        "Stage 5",
        "Stage 6"
    ]
}
```

### Get Printing
Get stages of printing process and its percentage progress from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinting]()
### Response: 
A JSON object containing the following fields:
* Key - percentage, stages
* Data Type - JSON Array
* Value - List of the percentage, List of stages

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPrinting
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "percentage": 
    [
        10,
        20,
        15,
        20,
        10,
        25
    ],  
    "stages": 
    [
        "Stage 1",
        "Stage 2",
        "Stage 3",
        "Stage 4",
        "Stage 5",
        "Stage 6"
    ]
}
```

### Get Post Diagnostic Test
Get stages of post diagnostic test process and its percentage progress from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPostDiagnosticTest]()
### Response: 
A JSON object containing the following fields:
* Key - percentage, stages
* Data Type - JSON Array
* Value - List of the percentage, List of stages

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetPostDiagnosticTest
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "percentage": 
    [
        10,
        20,
        15,
        20,
        10,
        25
    ],  
    "stages": 
    [
        "Stage 1",
        "Stage 2",
        "Stage 3",
        "Stage 4",
        "Stage 5",
        "Stage 6"
    ]
}
```
### Get Deep Cleaning
Get stages of deep cleaning process and its percentage progress from ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetDeepCleaning]()
### Response: 
A JSON object containing the following fields:
* Key - percentage, stages
* Data Type - JSON Array
* Value - List of the percentage, List of stages

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetDeepCleaning
Headers:
{
'content-type': 'application/json',
'accept': 'application/json',
'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Response: 
{
    "percentage": 
    [
        10,
        20,
        15,
        20,
        10,
        25
    ],  
    "stages": 
    [
        "Stage 1",
        "Stage 2",
        "Stage 3",
        "Stage 4",
        "Stage 5",
        "Stage 6"
    ]
}
```

#Process Transaction

## Send Process Action
Send the action of a process (start or end)
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendProcessAction]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
actionType	String	“start” or “end” of the process
processName	String	Name of the process
assetName	String	MST Name of the asset  
JobID	String	Id of the print job (if it is print job process)
technicianID	String	Id of the responsible employee
```

### Response: 
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Normal process example
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendProcessAction
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: {
    "actionType": "Start",
    "processName": "Installation",
    "assetName": "MST-T1-002",
    "technicianID": "JBL003"
}

{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```
```
Print Job process example
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendProcessAction
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: {
    "actionType": "Start",
    "processName": "Printing",
    "assetName": "MST-T1-002",
    "JobID": "T1002001C",
    "technicianID": "JBL002"
}

{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```

### Send Process Status
Send the status of a process for each stage (pass, failed, skip)
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendProcessStatus]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
status	String	Status of the stage
processName	String	Name of the process
assetName	String	Id/MST Name of the asset  
stageNO	String	Stage of the process
sessionFileID	Number	Session Id / number of the process
```
### Response: 
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendProcessStatus
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: {
    "status": "Pass",
    "processName": "Pre-Diagnostic Test",
    "assetName": "MST-T1-002",
    "stageNO": "Stage 2",
    "sessionFileID": "67485"
}

{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```

## Send Printing Status
Send the status of the printing process (pass or fail)
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendPrintingStatus]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
status	String	Status of the stage
processName	String	Name of the process
assetName	String	Id/MST Name of the asset  
stageNO	String	Stage of the process
JobID	String	Id of the printing job task
sessionFileID	Number	Session Id / number of the process
```

### Response: 
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendPrintingStatus
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: {
    "status": "Pass",
    "processName": "Printing",
    "assetName": "MST-T1-002",
    "stageNO": 1,
    "JobID": “T1002003”,
    "sessionFileID": "36895"
}

{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```

## Send Report Issues
Send the report of an issue(s) from a process (Delay or Halt, if the particular stages is skipped or failed
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendReportIssues]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
actionType	String	“start” or “end” of the process
processName	String	Name of the process
assetName	String	No of the reported stage
stageNO	Number	Id of the print job (if it is printing)
```
### Response: 
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendReportIssues
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: {
    "actionType": "Delay",
    "processName": "Deep Cleaning",
    "assetName": "MST-T1-010",
    "stageNO": 3
}

{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```

## Get Incomplete Process List
Get incomplete process list from selected asset ThingWorx application and Database
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetIncompleteProcessList]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
Body: A JSON object containing the following fields:
Key	Data Type	Value
assetName	String	MST name/id of the selected asset
```

### Response: 
A JSON object containing the following fields:
* Key - id, options
* Data Type - JSON Array
* Value - List of all operator ID, List of all operator ID

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/GetIncompleteProcessList
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}

Body: {
    "assetName": "MST-T1-004"
}

Response: {
    "processes": [
        "Pre-Diagnostic",
        "Customer Startup",
        "Post-Diagnostic"
    ],
    "Pre-Diagnostic": {
        "stages": [
        "Stage 2",
        "Stage 3"
        ],
    "progress": {
        "Stage 4": "Skip",
        "Stage 2": "Skip"
    }
    },
    "Customer Startup": {
        "stages": [
            "Stage 1",
            "Stage 2"
        ],
    "progress": {
        "Stage 1": "Skip",
        "Stage 2": "Skip"
        }
    },
    "Post-Diagnostic": {
    "stages": [
        "Stage 1",
        "Stage 2"
        ],
    "progress": {
        "Stage 1": "Skip",
        "Stage 2": "Skip"
        }
    }
}
```

## Send Asset Overall Status
Send the overall/final status of an asset
### Request:
[/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendAssetOverallStatus]()

_**Body - A JSON object containing the following fields:**_
```
Key	Data Type	Value
status          overall status of the selected asset
assetName	Id of the asset
```
### Response: 
A JSON object containing the following fields:
* Key - dataShape, rows
* Data Type - JSON Array
* Value - ThingWorx service structure, Contain result response (“Success” if success)

```
Request:
https://navigate-sgp-test.corp.hpicloud.net/Thingworx/Things/HPI.MST.M5StackGateway.Thing/Services/SendReportIssues
Headers:
{
    'content-type': 'application/json',
    'accept': 'application/json',
    'appkey': '6cd95208-50f6-40ba-8fc3-3afc2cb627de'
}
Body: {
    "status": "Pass",
    "assetName": "MST-T1-010"
}

{
    "dataShape": {
        "fieldDefinitions": {
            "result": {
                "name": "result",
                "description": "",
                "baseType": "STRING",
                "ordinal": 0,
                "aspects": {}
                }
            }
        },
    "rows": [
        {
        "result": "Success"
        }
    ]
}
```