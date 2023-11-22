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
| testPassportNumber  | Field Name: "passportNumber"; Field Type: String; Access Modifier: private; Static: False   | "passportNumber"; String; private; False  |
| testFlightNo | Field Name: "flightNo"; Field Type: String; Access Modifier: private; Static: False | "flightNo"; String; private; False  |
| testFirstName | Field Name: "firstName"; Field Type: String; Access Modifier: private; Static: False | "firstName"; String; private; False  |
| testLastName | Field Name: "lastName"; Field Type: String; Access Modifier: private; Static: False | "lastName"; String; private; False  |
| testNumLuggage | Field Name: "numLuggage"; Field Type: int; Access Modifier: private; Static: False | "numLuggage"; int; private; False  |
| testCabinClass | Field Name: "cabinClass"; Field Type: char; Access Modifier: private; Static: False | "cabinClass"; char; private; False  |
| testConstructor | -1 < numLuggage < 4; cabinClass = 'F' or 'B' or 'P' or 'E' | 3; 'F'  |
| testToStringFormat | "PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F"  | "PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F"  |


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
| testOwner  | Field Name: "owner"; Field Type: Passenger | "owner"; Passenger  |
| testLuggageSlipIDCounter  | Field Name: "luggageSlipIDCounter"; Field Type: int; Static: True;   | "luggageSlipIDCounter"; int; True  |
| testLuggageSlipID | Field Name: "luggageSlipID"; Field Type: int;  | "luggageSlipID"; int  |
| testLabel  | Field Name: "label"; Field Type: String  | "label"; String  |
| testNoLabelConstructor  | slip1.owner: owner; slip1.label: "" | owner; ""  |
| testLabelConstructor  | slip2.owner: owner; slip2.label: "105" | owner; "105"  |
| testHasOwner  | slip1.owner: owner  | owner  |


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
| testSlips  | Field Type: ArrayList; Parameterized Type: LuggageSlip   | ArrayList; LuggageSlip |
| testConstructor | slips: Not Null; slips: Empty  | Not Null; Empty  |
| testAddLuggage | "Pieces Added: (3). Excess Cost: $0"; slips.size: 3 | "Pieces Added: (3). Excess Cost: $0"; 3  |
| testGetExcessLuggageCost | 0.0  | 0.0 |
| testGetExcessLuggageCostByPassenger | "No Cost"  | "No Cost" |
| testToString | "LUGGAGE MANIFEST:  1 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F 2 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F        3 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F" | "LUGGAGE MANIFEST: 1 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F 2 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F        3 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F"  |



## FlightTest
Test Data:  
Flight: flight  
flightNo: "AA123"
destination: "Tobago"  
origin: "Grenada"      
flightDate: 1111-11-11 11:11:11  
manifest: Empty   (initially)

Same Passenger as previous

| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testFlightNo  | Field Type: String; Access Modifier: private; Static: False | String; private; False  |
| testDestination | Field Type: String; Access Modifier: private; Static: False | String; private; False  |
| testOrigin | Field Type: String; Access Modifier: private; Static: False | String; private; False  |
| testFlightDate | Field Type: LocalDateTime; Access Modifier: private; Static: False  | LocalDateTime; private; False  |
| testManifest | Field Type: LuggageManifest; Access Modifier: private; Static: False  | LuggageManifest; private; False  |
| testConstructor | "AA123"; "Tobago"; "Grenada"; 1111-11-11 11:11:11; manifest: Not Null  | "AA123"; "Tobago"; "Grenada"; 1111-11-11 11:11:11; manifest: Not Null  |
| testCheckInLuggage | "Invalid flight"; "Pieces Added: (3). Excess Cost $0" | "Invalid flight"; "Pieces Added: (3). Excess Cost $0" |
| testPrintLuggageManifest | "LUGGAGE MANIFEST:  1 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F 2 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F        3 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F"  | "LUGGAGE MANIFEST:  1 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F 2 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F        3 PP NO. AB12345 NAME: JOHN.DOE NUMLUGGAGE: 3 CLASS: F"  |
| testgetAllowedLuggage | 3; 2; 1; 0; Static: True  | 3; 2; 1; 0; True |
| testToString | "AA123 DESTINATION: Tobago ORIGIN: Grenada 1111-11-11 11:11:11"  | "AA123 DESTINATION: Tobago ORIGIN: Grenada 1111-11-11 11:11:11"  |




## CompilerTest
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testCompiler  | Passenger.class: True; LuggageSlip.class: True; LuggageManifest.class; Flight.class: True; PassengerTest.class: True; LuggageSlipTest.class: True; LuggageManifestTest.class; FlightTest.class: True  | True; True; True; True; True; True; True; True;  |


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
