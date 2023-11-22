# Test Cases
## Important Test Cases
### Test Case ID: 01
Test Name:  
Objective:  
Precondition:  
Test Data:  
Steps:  
Expected Results:  
Actual Results:  
Pass/Fail Criteria:  
Notes:  


### Test Case ID: 02
Test Name:    
Objective:  
Precondition:  
Test Data:  
Steps:  
Expected Results:  
Actual Results:  
Pass/Fail Criteria:  
Notes:  

### Test Case ID: 03
Test Name:  
Objective:  
Precondition:  
Test Data:  
Steps:  
Expected Results:  
Actual Results:  
Pass/Fail Criteria:  
Notes:  


## PassengerTest
Test Data:  
passportNumber = "AB12345"   
firstName = "John"    
lastName = "Doe"    
flightNo = "AA123"    
cabinClass = 'F'   
numLuggage = 3  

| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testPassportNumber  | Field Name: "passportNumber"; Field Type: String; Access Modifier: private; Static: False   | Content Cell  |
| testFlightNo | Field Name: "flightNo"; Field Type: String; Access Modifier: private; Static: False | Content Cell  |
| testFirstName | Field Name: "firstName"; Field Type: String; Access Modifier: private; Static: False | Content Cell  |
| testLastName | Field Name: "lastName"; Field Type: String; Access Modifier: private; Static: False | Content Cell  |
| testNumLuggage | Field Name: "numLuggage"; Field Type: int; Access Modifier: private; Static: False | Content Cell  |
| testCabinClass | Field Name: "cabinClass"; Field Type: char; Access Modifier: private; Static: False | Content Cell  |
| testConstructor | -1 < numLuggage < 4; cabinClass = 'F' or 'B' or 'P' or 'E' | Content Cell  |
| testToStringFormat | "PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F"  | Content Cell  |


## LuggageSlipTest
Test Data:  
Passenger: owner
passportNumber: "AB12345"   
firstName: "John"    
lastName: "Doe"    
flightNo: "AA123"    
cabinClass: 'F'   
numLuggage: 3


LuggageSlip: slip1  
owner: owner  
luggageSlipID: 1  
label: ""  

LuggageSlip: slip2   
owner: owner  
luggageSlipID: 2  
label: "105"  
  
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testOwner  | Field Name: "owner"; Field Type: Passenger | Content Cell  |
| testLuggageSlipIDCounter  | Field Name: "luggageSlipIDCounter"; Field Type: int; Static: True;   | Content Cell  |
| testLuggageSlipID | Field Name: "luggageSlipID"; Field Type: int;  | Content Cell  |
| testLabel  | Field Name: "label"; Field Type: String  | Content Cell  |
| testNoLabelConstructor  | slip1.owner: owner; slip1.label: "" | Content Cell  |
| testLabelConstructor  | slip2.owner: owner; slip2.label: "105" | Content Cell  |
| testHasOwner  | slip1.owner: owner  | Content Cell  |


## LuggageManifestTest
Test Data:  
Passenger: 
passportNumber: "AB12345"   
firstName: "John"    
lastName: "Doe"    
flightNo: "AA123"    
cabinClass: 'F'   
numLuggage: 3  

Flight: flight  
flightNo:   
destination: "Tobago"  
origin: "Grenada"    
flightDate: 1111-11-11 11:11:11 
manifest:  

| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testSlips  | Field Type: ArrayList; Parameterized Type: LuggageSlip   | Content Cell  |
| testConstructor | slips: Not Null; slips: Empty  | Content Cell  |
| testAddLuggage | "Pieces Added: (3). Excess Cost: $0"; slips.size: 3 | Content Cell  |
| testGetExcessLuggageCost | 0.0  | Content Cell  |
| testGetExcessLuggageCostByPassenger | "No Cost"  | Content Cell  |
| testToString | "LUGGAGE MANIFEST: 1 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F 2 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F        3 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F" | Content Cell  |



## FlightTest
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testFlightNo  | Content Cell  | Content Cell  |
| testOrigin | Content Cell  | Content Cell  |
| testFlightDate | Content Cell  | Content Cell  |
| testManifest | Content Cell  | Content Cell  |
| testConstructor | Content Cell  | Content Cell  |
| testCheckInLuggage | Content Cell  | Content Cell  |
| testPrintLuggageManifest | Content Cell  | Content Cell  |
| testgetAllowedLuggage | Content Cell  | Content Cell  |
| testToString | Content Cell  | Content Cell  |
| getAllowedLuggage | Content Cell  | Content Cell  |

## CompilerTest
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testCompiler  | Content Cell  | Content Cell  |


## CopierTest
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testEmptyFolder  | Content Cell  | Content Cell  |
| testFolderMissingItems  | Content Cell  | Content Cell  |
| testCopyAll | Content Cell  | Content Cell  |

## testReports
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testPassengerReport | Content Cell  | Content Cell  |
| testLuggageSlipReport | Content Cell  | Content Cell  |
| testLuggageManifestReport | Content Cell  | Content Cell  |
| testFlightReport | Content Cell  | Content Cell  |


## testRunAllTests
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testingExecuter  | Content Cell  | Content Cell  |


## GetUnzippedPathsTest
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testTraverseFolder_DirectoryExists | Content Cell  | Content Cell  |
| testTraverseFolder_DirectoryDoesNotExist  | Content Cell  | Content Cell  |



# Test Suite

# Demo Video
