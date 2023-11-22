# Test Cases
## Important Test Cases
### Test Case ID: 01
Test Name: UnzipUtilityTest.testUnzip()     
Objective: Test the unzipping functionality of the `unzip(String)` method from the `UnzipUtility` Class. The `unzip(String)` method returns a file path as a `String` to the unzipped file.  
Precondition: A path to a valid .zip file must be parsed to the method.    
Test Data: "path/to/zip/file.zip"  
Steps: 1. Create a mock of the FileInputStream  
2. Create a mock of the ZipInputStream  
3. Mock the behavior of the FileInputStream  
4. Create the File and file path for file.zip  
5. Parse "path/to/zip/file.zip" to `unzip(String)` and store the result   
6. Compare the results of 4. and 5.      
Expected Results:  "path/to/zip/file"   
Actual Results:  "path/to/zip/file"  
Pass/Fail Criteria:  Fails on any variation between the Strings  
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
| testEmptyFolder  | False  | False |
| testFolderMissingItems  | False | False |
| testCopyAll | True  | True | 

## testReports
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testPassengerReport | 16; 6; "Ensure the Passenger constructor uses the 4 input parameters correctly, sets the numLuggage variable randomly and sets the cabinClass variable randomly   Passenger to String wasn't in this form 'PP NO. TA890789 NAME: J.BEAN NUMLUGGAGE: 3 CLASS: E'"  | Infrequent results; fails or passes randomly |
| testLuggageSlipReport | 14; 4; "Ensure variable name is luggageSlipIDCounter,static, of type int, and private in the LuggageSlip class  This constructor should include String label as a parameter and  initialise the variables of the class with the parameters parsed in This constructor should initialise the variables of the class with the parameters parsed in and set label to an empty String This method should check if the if owner of this LuggageSlip passportNumber equals to one parsed in. If it matches return true else return false   Ensure variable name is luggageSlipID, a String and private in the LuggageSlip Class. Also it is set to a combination of the flightNo, passenger last name and the luggageSlipIDCounter"   | Infrequent results; fails or passes randomly  |
| testLuggageManifestReport | 20; 12; "This method suppose to taken in a passportNumber and return the excess cost this passenger is required to pay by iterating through the slips collection and checking to see if the passportNumber parsed in equals to the owner's passportNumber of that slip. The method should've then returned label attached to that slip if any, otherwise returned 'No Cost'    This method should've iterated through the slips collection calling the toString method of the LuggageSlip class "  | Infrequent results; fails or passes randomly |
| testFlightReport | 16; 5; "Ensure this method returns the correct integer based on the char parsed in and is a static method. Eg. if 'F' is parsed it should return 3. This method should also be static.  Ensure Flight's toString method returns the string in this format: BW817 DESTINATION: TOBAGO ORIGIN: TRINIDAD 2017-01-13T17:09:42.411  Check if a passenger.flightNo matches flight.flighNo. If it does return the string which is returened from the call of addLuggage of LuggageSlip class else return Invalid flight This method return the string from the call of manifest.toString() Ensure the constructor creates a new LuggageManifest object and initializes the class variables"  | Infrequent results; fails or passes randomly  |

## testOverallReport
| TestName | Expected Result | Actual Result |
| ------------- | ------------- | ------------- |
| testAddReport | 4 | 4 |
| testRemoveReport  | 1 | 1 |
| testGetTotalMark | 71 | ~ |
| testGetTotalMarkByReport | 16; 14; 20; 16 | ~ |
| testGetAcquiredMarkByReport | 16; 14; 20; 16 | ~ |
| testGetAcquiredMark | 71 | ~ |
| testGetReportName | "Passenger"; "LuggageSlip"; "LuggageManifest"; "Flight" | True |
| testGetRecommendationByReport | passengerReport; luggageSlipReport; luggageManifestReport; flightReport | ~ |

## PDFGeneratorTest
| TestName | Expected Result | Actual Result |
| ------------- | ------------- | ------------- |
| testPDFGenerator | True | ~ |
| testFailedPDFGenerator | "PDF file was not created correctly." | ~ |

## UnzipUtilityTest
| TestName | Expected Result | Actual Result |
| ------------- | ------------- | ------------- |
| testUnzip |  path/to/zip/file | ~ |

## GetUnzippedPathsTest
| TestName | Expected Result | Actual Result |
| ------------- | ------------- | ------------- |
| testTraverseFolder_DirectoryExists | True | True |
| testTraverseFolder_DirectoryDoesNotExist  | True | True |


## testRunAllTests
| TestName | Expected Result| Actual Result |
| ------------- | ------------- | ------------- |
| testingExecuter  | 4 | 4 |







# Test Suite
![image](https://github.com/TeamVIIII/OOP2/assets/149980988/1153fe1e-0635-493a-a109-70c17440d9e2)

# Demo Video

Click here to get our Demo Video ----> [Video](https://youtu.be/K1pAUXj2Dyc)