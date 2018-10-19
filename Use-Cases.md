## Use case name: 0) Login
* Participating Actors: User (patient, provider), User database
* Goal: Login to the application
* Trigger: User opens application
* Precondition: User has not logged in or they logged out of previous session, user has internet connection
* Postcondition: User successfully logged in
* Qualities:  UserID
* Constraints: UserID >= 8 characters
* Includes:
* Extends:
* Related Artifacts: US 03.01.01, US 03.01.02
* Notes:
* Open Issues
#### Basic flow
    1. User opens the application
    2. System prompts user to enter userID
    3. User enters their userID
    4. System checks database if userID is valid, if so they are logged in according to their role.
#### Exception
    4 User has input an invalid userID <br />
    4.1 System prompts that userID does not exist suggests user to signup. Does not erase entered userID so user can edit if they made a mistake. <br />
    4.2 Go to 2 <br/>

    4 User has input a userID with less than 8 characters <br />
    4.1 System prompts that userID must be longer than 8 characters. Does not erase entered userID. <br />
    4.2 Go to 2 <br/>

***

## Use case name: 1) Log out
* Participating Actors: User (patient or provider)
* Goal: Log out of a user's own profile
* Trigger: User indicates they want to log out of their profile
* Precondition: User logged in
* Postcondition: User logged out
#### Basic flow
    1. User selects option to log out
    2. System logs user out
#### Exception
***

## Use case name: 2) Create a User
* Participating Actors: User database, User (Patient/Provider)
* Goal: create a user profile
* Trigger: User indicates they want to create a user profile
* Precondition: Start the app and connect to internet
* Postcondition: User profile created
* Qualities:  userid, contact information (email address and phone number)
* Constraints:  userid >= 8 characters, user id has to be unique
* Includes
* Extends
* Related Artifacts: US 03.01.01, US 03.01.02, US 03.01.03, US 07.01.01
* Notes:
* Open Issues
#### Basic flow
    1. User inputs contact information
    2. System generates userid -> saves user's info into database.  Informs user of their userID.
#### Exception
 

***

## Use case name: 3) View user info
* Participating Actors: User database, User (patient/provider)
* Goal: View a user profile
* Trigger: User indicates they want to view a user's profile
* Precondition: User logged in (patient or provider)
* Postcondition: User profile viewed
* Qualities:
* Constraints:
* Includes
* Extends
* Related Artifacts: US 03.02.01, US 03.03.01, US 06.01.01
* Notes:
* Open Issues: offline use
#### Basic flow
    1. User selects user they want to see information for.
    2. System contacts server to get profile information and displays contact information.
    3. User enjoys viewing the information.
#### Exception

***

## Use case name: 4) Modify user info
* Participating Actors: User database, User (patient/provider)
* Goal: modify personal user profile
* Trigger: User indicates they want to modify their user profile
* Precondition: User logged in (patient or provider)
* Postcondition: user profile edited
* Qualities:  
* Constraints: userid >= 8 numeric-characters, user id has to be unique
* Includes
* Extends
* Related Artifacts: US 03.02.01, US 03.03.01, US 06.01.01
* Notes:
* Open Issues: offline use
#### Basic flow
    1. System displays profile information
    2. User can choose to edit profile information (userID, email, phone number).  They hit save when finished.
    3. System pushes changes to database or saves to local file if offline
#### Exception
    2 User enters less than 8 numeric-characters or at least one character is non numeric.
    2.1 System notifies user that userID must be numeric and at least 8 characters
    2.2 go to 2

    2 User enters a userID that's already in use
    2.1 System notifies the user that the userID is already in use
    2.2 go to 2
***

## Use case name: 5) Browsing Patients
* Participating Actors: Health care provider
* Goal: See all patients for a specific health care provider (can filter results)
* Trigger: User indicates they want to see their patients
* Precondition: User logged in
* Postcondition: See patients based on filtering
#### Basic flow
    1. System displays all patients
    2. User can choose to select a specific patient -> go to use cases 7
***

## Use case name: 6) Assignment of patient
* Participating Actors: Care provider
* Goal: assigning patient
* Trigger: care provider indicate they want to assign a patient
* Precondition: Starting the app, logged in as care provider, patient exists
* Postcondition: Patient assigned
* Qualities:  
* Constraints:  
* Includes
* Extends
* Related Artifacts: US 07.01.01
* Notes:
* Open Issues:
#### Basic flow
    1. Care provider enters patient’s id they want to assign
    2. System checks if patient exists, if succeed, add to care provider’s roster
#### Exception

## Use case name: 7) Delete a user
* Participating Actors: User (patient, provider)
* Goal: Delete a user and all its related data 
* Trigger: User indicates a user to be deleted
* Precondition: User logged in
* Postcondition: User’s contact information, its problems and its records are all removed from the database
#### Basic flow
    1. System removes all user’s data from database
#### Exception

## Use case name: 8) Unassign a patient
* Participating Actors: Provider
* Goal: Provider removes a patient from their list of patients
* Trigger: Provider indicates they want to unassign a patient
* Precondition: Provider logged in
* Postcondition: Patient is removed from the provider’s list of patients in the database
#### Basic flow
    1. Provider select patient to unassign
    2. System remove patient from provider’s list of patients in the database
#### Exception

## Use case name: 9) Browsing Problems
* Participating Actors: User (patient, provider)
* Goal: See all problems of a patient (with filters available)
* Trigger: User indicates they want to see problems
* Precondition: User logged in
* Postcondition: See all problems (with filters) of a patient ids
* Qualities:  
* Constraints:  
* Includes:
* Extends:
* Related Artifacts: US 07.01.01, US 01.02.01, US 04.02.01, US 04.01.01, US 04.02.01
* Notes:
* Open Issues:
#### Basic flow
    1. System displays all problems related to set of patient ids,
    2. User adds query filter to narrow the search results
    3. System update and display all related problems
    4. User can choose to select a problem -> go to use cases 5,6
***

## Use case name: 10) Create or Add Problem
* Participating Actors: User (patient, provider)
* Goal: create a problem
* Trigger: User indicates they want to create a problem
* Precondition: User logged in
* Postcondition: Problem created
* Qualities:  title, date, description, number of records
* Constraints: title < 30 chars; description < 300 chars
* Includes:
* Extends:
* Related Artifacts: US 01.01.01, US 01.01.02, US 01.01.03
* Notes: offline add
* Open Issues
#### Basic flow
    1. User inputs title, description
    2. System generates date, saves problem and its details into database
#### Exception
    1 User inputs violate constraint<br/>
    1.1 System rejects inputs<br/>
    1.2 Go to 1</br>

***

## Use case name: 11) View a problem
* Participating Actors: User (patient, provider)
* Goal: Displays all details about 1 problem
* Trigger: User indicates they want to view a problem
* Precondition: User logged in, user specifies specific problem
* Postcondition: Show details about problem and list of record
* Qualities:  title, date, description, number of records
* Constraints:
* Includes:
* Extends:
* Related Artifacts: US 02.01.01
* Notes:
* Open Issues:
#### Basic flow
    1. System displays problem details and its records
    2. User can click on records to go to use case 2,3
#### Exception

***

## Use case name: 12) Modifying Problem
* Participating Actors: User (patient, provider)
* Goal: changes details of a problem
* Trigger: User indicates they want to modify a problem
* Precondition: User logged in, select problem
* Postcondition: Problem modified
* Qualities:  title, date, description, number of records
* Constraints:  title < 30 chars; description < 300 chars
* Includes:
* Extends:
* Related Artifacts: US 01.03.01, US 01.04.01, US 08.01.01
* Notes: offline edit, deletion
* Open Issues
#### Basic flow
    1. User edits title, date, description
    2. System saves changed problem and its details into database
    3. User could also add a record
    4. Go to user case 1
#### Exception
    1 User inputs violate constraint <br/>
    1.1 System rejects inputs <br/>
    1.2 Go to 1 <br/>

***

## Use case name: 13) Delete a Problem
* Participating Actors: Patient
* Goal: Delete a problem of patient
* Trigger: User indicates they want to delete a problem
* Precondition: User logged in
* Postcondition: Problem and its related records are deleted from patient's profile
#### Basic flow
    1. User selects a problem to be deleted
    2. System deletes the problem and its related records from user's profile in the database
#### Exception
***

## Use case name: 14) Browsing Records (advance search?)
* Participating Actors: User (patient, provider)
* Goal:see all records of a problem of a patient
* Trigger: User indicates they want to see records for a particular problem
* Precondition: User logged in, selected a problem
* Postcondition: See all records related to a specific problem of a specific patient
#### Basic flow
    1. System displays all records related to a specific problem of a specific patient
    2. User can choose to select a specific record -> go to use cases 2
#### Exception
    1 Device is offline <br/>
    1.1 System go to 1 but use offline storage instead <br/>
***

## Use case name: 15) View a Medical Record
* Participating Actors: User (patient, provider)
* Goal: Displays all details about 1 record
* Trigger: User indicates they want to view a record
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Show details about record
* Qualities:  title, comment, date, description, geolocation, body photos, photos
* Constraints:
* Includes:
* Extends:
* Related Artifacts: US 01.05.01, US 02.02.01, US 02.03.01,US 02.04.01,US 02.05.01,US 02.06.01, US 02.07.01, US 02.08.01, US 09.01.02, US 09.03.01, US 11.03.01, US 11.04.01, US 10.02.01, US 09.02.01, US 10.03.01, US 11.04.01, US 02.10.01
* Notes:
* Open Issues:
#### Basic flow
    1. System displays record
    2. User can choose to open map or display photo
    3. System display map or photo according to user’s choice
#### Exception

***
## Use case name: 16) Create or Add Medical Record
* Participating Actors: Patient
* Goal: create a medical record and add it to a specific problem
* Trigger: Patient indicates they want to create a record
* Precondition: Patient logged in, know what they want to put in the medical record, problem exists
* Postcondition: Record created
* Qualities:  title, comment, date, description, geolocation, body photos, photos
* Constraints: number of photos, size of photo <  65536 bytes, number of body photos >= 2
* Includes:
* Extends:
* Related Artifacts: US 01.05.01, US 02.02.01, US 02.03.01,US 02.04.01,US 02.05.01,US 02.06.01, US 02.07.01, US 02.08.01, US 09.01.02, US 09.03.01, US 11.03.01, US 08.01.01, US 09.01.01, US 10.01.01, US 11.01.01, US 11.02.01
* Notes: offline add
* Open Issues
#### Basic flow
    1. Patient inputs geolocation, title, comment, body photos, photos
    2. System generates date, saves record and its details into database
#### Exception
    1 Patient inputs violate constraint <br />
    1.1 System rejects inputs <br />
    1.2 Go to 1 <br/>

***


## Use case name: 17) Add Comment record
* Participating Actors: Health care provider
* Goal: create a medical record with only comment and add it to a problem
* Trigger: Provider indicates they want to create a comment record
* Precondition: Provider logged in
* Postcondition: Comment Record created
#### Basic flow
    1. Provider inputs comment
    2. System generates date, saves record and its comment into database
#### Exception
***


## Use case name: 18) Modifying Medical Record
* Participating Actors: User (patient)
* Goal: changes details of a record
* Trigger: User indicates they want to create a record
* Precondition: User logged in, know what they want to put in the medical record, problem exists, record exists  
* Postcondition: Record modified
* Qualities:  title, comment, date, description, geolocation, body photos, photos
* Constraints: number of photos, size of photo <  65536 bytes, number of body photos >= 2
* Includes:
* Extends:
* Related Artifacts: US 01.05.01, US 02.02.01, US 02.03.01,US 02.04.01,US 02.05.01,US 02.06.01, US 02.07.01, US 02.08.01, US 09.01.02, US 09.03.01, US 11.03.01,  US 11.04.01, US 10.02.01, US 09.02.01, US 07.01.01, US 08.01.01, US 09.01.01, US 10.02.01, US 10.01.01, US 11.01.01, US 11.02.01

* Notes: offline edit
* Open Issues:
#### Basic flow
    1. User edits geolocation, title, comment, body photos, photos
    2. System saves changed record and its details into database
#### Exception
    1 User inputs violate constraint <br/>
    1.1 System rejects inputs <br/>
    1.2 Go to 1 <br/>

***


## Use case name: 19) Delete a Record
* Participating Actors: User (patient)
* Goal: Delete a specific record on database
* Trigger: User clicks yes on confirmation dialog box
* Precondition: User logged in, on record list activity
* Postcondition: Record deleted from database
#### Basic flow
    1. Patient is on a problem's record list activity.
    2. Patient long clicks on record list item to be deleted.
    3. An edit and a delete button appears on the record list item.
    4. Patient clicks delete button.
    5. A popup confirmation dialog box opens.
    6. Uses clicks yes
    5. The record is permanently removed from the list.

#### Exception

***


## Use case name: 20) View a photo
* Participating Actors: User (patient, provider)
* Goal: Display records’ photos
* Trigger: User indicates they want to view photos for a record 
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Show records’ photos
#### Basic flow
    1. System displays records’ photos
#### Exception

## Use case name: 21) Delete a record’s photos
* Participating Actors: User (patient)
* Goal: Delete a record’s photos
* Trigger: User indicates they want to delete a record’s photo
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Photo deleted from database
#### Basic flow
    1. User selects and delete a record’s photo
    2. System delete the photo from database
#### Exception

## Use case name: 22) Add a record’s photo
* Participating Actors: User (patient)
* Goal: Add a photo to record
* Trigger: User indicates they want to add photo to record
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Record’s photo added into database
#### Basic flow
    1. User added a record’s photo 
    2. System add record’s photo into database
#### Exception

## Use case name: 23) View geolocation
* Participating Actors: User(patient, provider)
* Goal: view on a map location of a specific record
* Trigger: User indicates they want to view geolocation
* Precondition: User selected a record
* Postcondition: A marker that indicates where the records was recorded is displayed on the map
#### Basic flow
    1. System displays marker of record on map
#### Exception
***

## Use case name: 24) Add geolocation
* Participating Actors: User(patient)
* Goal: add a map location to a specific record
* Trigger: User indicates they want to add geolocation
* Precondition: User selected a record
* Postcondition: Geolocation for record is saved into database
#### Basic flow
    1. User inputs map data
    2. System saves that map data into record
#### Exception
***

## Use case name: 25) Modify geolocation
* Participating Actors: User(patient)
* Goal: modify a map location to a specific record
* Trigger: User indicates they want to modify geolocation
* Precondition: User selected a record
* Postcondition: Geolocation for record is saved into database
#### Basic flow
    1. User inputs map data
    2. System saves that map data into record
#### Exception
***

## Use case name: 26) Delete a Geolocation
* Participating Actors: User (patient)
* Goal: Delete a specific geolocation of a record on database
* Trigger: User indicates which geolocation of which record they want to delete
* Precondition: User logged in, on record view activity
* Postcondition: Specific record’s geolocation deleted from database
#### Basic flow
    1. System removes specific record’s specific geolocation from database
#### Exception

***

## Use case name: 27) View a Body location
* Participating Actors: User (patient, provider)
* Goal: Display on body location information for a record
* Trigger: User indicates they want to view a body location for a record 
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Show  body location data
#### Basic flow
    1. System displays body location data
#### Exception

## Use case name: 28) Modify a Body location
* Participating Actors: User (patient)
* Goal: Modify a record’s body location data
* Trigger: User indicates they want to modify body location data
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Body location data modified and saved into database
#### Basic flow
    1. user modifies body location data
    2. System saves modified body location data into database
#### Exception

## Use case name: 29) Add a Body location
* Participating Actors: User (patient)
* Goal: Add a record’s body location data
* Trigger: User indicates they want to add body location data
* Precondition: User logged in, user specifies specific problem, specific record,  record exists
* Postcondition: Body location data added and saved into database
#### Basic flow
    1. user modifies body location data
    2. System saves body location data into database
#### Exception

## Use case name: 30) Delete a Body location data
* Participating Actors: User (patient)
* Goal: Delete a specific body location data of a record on database
* Trigger: User indicates which body location data of which record they want to delete
* Precondition: User logged in
* Postcondition: Specific record’s body location data deleted from database
#### Basic flow
    1. System removes specific record’s specific body location data from database
#### Exception

## Use case name: 31) Search
* Participating Actors: User (patient,l provider)
* Goal: Queries all relevant problems and records matching search terms
* Trigger: User indicates their search terms
* Precondition: User logged in
* Postcondition: Display all problems and records matching search terms
#### Basic flow
    1. User inputs search terms
    2. System displays all problems and records matching search terms
#### Exception
User’s inputs does not match any problems or records
      1.1 System raises “no results”     

## Use case name: 32) Notification
* Participating Actors: System, User
* Goal: notifies user to create a new record
* Trigger: alarm
* Precondition: specified time for alarm
* Postcondition: patient was reminded
* Qualities:  
* Constraints:  
* Includes
* Extends
* Related Artifacts: US 02.09.01
* Notes:
* Open Issues:
#### Basic flow
    1. System sets off alarm, creates push notification
    2. User clicks on notification, go to -> user case 1
#### Exception

***


## Use case name: 33) Show slideshows photos for a problem
* Participating Actors: User (patient,l provider)
* Goal: Displays all photos for a problem
* Trigger: User indicates which problem they want to see photos for
* Precondition: User logged in, on problem view activity
* Postcondition: Display all photos for that problem in a slide show
#### Basic flow
    1. System displays all all photos for that problem in a slide show
#### Exception
***

## Use case name: 34) View all geolocation of all records in a problem
* Participating Actors: User(patient, provider)
* Goal: view on a map location of all records associated with a problem
* Trigger: User indicates they want to view a problem's geolocations
* Precondition: User selected a problems
* Postcondition: Multiple markers that indicates records' locations for a specific problem
#### Basic flow
    1. System displays marker of all records' locations on map
#### Exception
***



