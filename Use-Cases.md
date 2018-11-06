
# Table of contents

|0.[Login](#login) | 20. [View a Photo](#viewphoto)  |
|:-------------------|:-------|
|1. [Log Out](#logout) | 21. [Delete a record’s photos](#derp)  |
|2. [Create A User](#createuser) | 22. [Add a record’s photo](#arp)  |
|3. [View User Info](#viewuser) | 23. [View geolocation](#vgl)  |
|4. [Modify User Info](#modifyuserinfo) | 24. [Add geolocation](#agl)  |
|5. [Browse Patients](#browsepatients) | 25. [Modify geolocation](#mgl)  |
|6. [Assignment of Patient](#assignmentpatient) | 26. [Delete a Geolocation](#dgl)  |
|7. [Delete a User](#deleteuser) | 27. [View a Body location](#vbl)  |
|8. [Unassign a Patient](#unassignpatient) | 28. [Modify a Body location](#mbl)  |
|9. [Browse Problems](#browseproblems) | 29. [Add a Body location](#abl)  |
|10. [Add a Problem](#addproblem) | 30. [Delete a Body location data](#deletebody) | 
|11. [View a problem](#viewproblem) | 31. [Search](#search) |
|12. [Modify Problem](#modifyproblem) | 32. [Notification](#notif) |
|13. [Delete a Problem](#deleteproblem) | 33. [Show Slideshows Photos For A Problem](#ssp) |
|14. [Browse Records](#browserecords) | 34. [View All Geolocation of All Records in A Problem](#viewgeoprob) |
|15. [View a Medical Record](#viewmedicalrecord) | 35. [Add Notification Alarm](#ana) |
|16. [Create or Add Medical Record](#addmedicalrecord) | 36. [Delete Notification](#deletenotification) |
|17. [Add Comment record](#addcommentrecord) | 37. [Browse Notification Alarms](#bna) |
|18. [Modify Medical Record](#modifymedicalrecord) | 38. [Modify Notification Alarm](#mna) |
|19. [Delete a Record](#deleterecord) | |


| Use case name: <a name="login"></a> | 0) Login <img width=1000/> |
| ------------- | :----------------------------------------------------------------------------------------------|
| Participating Actors: | User (Patient, Provider), User database |
| Goal: | Login to the application |
| Trigger: | User opens application |
| Precondition: | User has not logged in or they logged out of previous session, User has internet connection |
| Postcondition: | User successfully logged in |
| Constraints: | UserID >= 8 numeric characters |
| Related Artifacts: |US 03.01.01, US 03.01.02 |
| Basic flow |1. User opens the application <br> 2. System prompts User to enter UserID <br> 3. User enters their UserID <br> 4. System checks database if UserID is valid, if so they are logged in according to their role. |
| Exception | 4 User has input an invalid UserID <br> 4.1 System prompts that UserID does not exist suggests User to signup. <br> Does not erase entered UserID so User can edit if they made a mistake. <br> 4.2 Go to 2 <br><br> 4 User has input a UserID with less than 8 characters or non numeric characters <br> 4.1 System prompts that UserID must be longer than 8 characters and they must all be numeric. <br> Does not erase entered UserID. <br> 4.2 Go to 2 |

***

| Use case name: <a name="logout"></a>| 1) Log out <img width=1000/>|
| ------------- | :----------------------------------------------------------------------------------------------|
| Participating Actors: | User (Patient/Provider) |
| Goal: | Log out of a User's own profile |
| Trigger: | User indicates they want to log out of their profile |
| Precondition: | User logged in |
| Postcondition: | User logged out |
| Related Artifacts: | US 03.01.01 |
| Basic flow | 1. User selects option to log out <br> 2. System logs User out 3. User sees Login/Signup screen|

***

| Use case name: <a name="createuser"></a>| 2) Create a User <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User database, User (Patient/Provider)|
| Goal: | Create a User profile |
| Trigger: | User indicates they want to create a User profile |
| Precondition: | Start the app and connect to internet |
| Postcondition: | User profile created |
| Constraints: | UserID >= 8 numeric characters, UserID has to be unique |
| Related Artifacts: | US 03.01.01, US 03.01.02, US 03.01.03 |
| Basic flow | 1. User inputs contact information (email address and phone number) <br> 2. System generates UserID -> saves User's info into database. <br> Informs User of their UserID. Returns user to Login  <br> screen with their new userID filled in. |

***


| Use case name: <a name="viewuser"></a> | 3) View User info <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User database, User (Patient/Provider) |
| Goal: | View a User profile |
| Trigger: | User indicates they want to view a User's profile |
| Precondition: | User logged in (Patient/Provider) |
| Postcondition: | User profile viewed |
| Related Artifacts: | US 03.03.01 |
| Note: | In storyboard this is only implemented for patient but in the future will be implemented for provider. |
| Basic flow | 1. User selects User they want to see information for. <br> <br> 2. System contacts server to get profile information and displays contact information. <br> 3. User views the information. |

***

| Use case name: <a name="modifyuserinfo"></a> | 4) Modify User info <img width=1000/>
| --------------| :----------------|
| Participating Actors: | User database, User (Patient/Provider) |
| Goal: | User’s profile is modified as they wish |
| Trigger:  |User indicates they want to modify their own User profile |
| Precondition:  | User logged in (Patient/Provider) |
| Postcondition:  |User profile edited |
| Constraints:  | UserID >= 8 numeric characters, UserID has to be unique |
| Related Artifacts: | US 03.02.01| 
| Basic flow | 1. System displays profile information <br> 2. User can choose to edit profile information (UserID,  email, phone number).  They hit save when finished. <br> 3. System pushes changes to database and returns User to previous screen | 
| Exception | 2 User enters less than 8 numeric characters or at least one character is non numeric. <br> 2.1 System notifies User that UserID must be numeric and at least 8 characters <br> 2.2 go to 2<br><br>2 User enters a UserID that's already in use <br> 2.1 System notifies the User that the UserID is already in use <br> 2.2 go to 2 |

***

| Use case name:  <a name="browsepatients"></a> | 5) Browse Patients <img width=1000/> |
| --------------| :----------------|
| Participating Actors:  |Provider |
| Goal: See all | Patients for a specific Provider (can filter results) |
| Trigger: | Provider indicates they want to see their Patients |
| Precondition:  |Provider logged in |
| Postcondition: | See Patients based on filtering |
| Related Artifacts: | US 06.01.01 |
| Basic flow | 1. System displays assigned Patients based on filters<br> 2. Provider can choose to select a specific Patient -> go to use case “Browse Problems” for that patient. Could also assign a Patient to themselves -> Go to use case "Assignment of Patient" | 
| Exception | 1. No Patients assigned to Provider <br> 1.1 List view displays "No Patients assigned" <br> 1.2 Go to 2. <br><br>1 User adds query filter to narrow the search results <br> 1.1 System updates display to match filter requirements <br> 1.2 Go to 2. <br><br>1 User adds query filter and now no results match <br> 1.1 System updates display to say "No results match query" <br> 1.2 Go to 2. | 
*** 

| Use case name: <a name="assignmentpatient"></a> | 6) Assignment of Patient <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Provider |
| Goal: | assigning Patient to a Provider |
| Trigger:|  Provider indicates they want to assign a Patient to themself |
| Precondition: | Logged in as Provider, Patient exists |
| Postcondition:  |Patient assigned to Provider |
| Related Artifacts:  |US 07.01.01 |
| Basic flow | 1. Provider enters Patient’s UserID they want to assign to themselves <br> 2. System checks if Patient exists, if succeed, add to Provider’s roster.  Pushes changes to database. List of Patients in “Browse Patients” is updated accordingly. Provider is returned to "Browse Patients". |
| Exception | 2. UserID does not exist or is not a Patient <br> 2.1 System prompts Provider that they have entered an improper UserID <br> 2.2 System does not clear the entered UserID as the Provider may have made a simple mistake they may want to correct. <br>2.3 Return to 1 |
***

| Use case name: <a name="deleteuser"></a> | 7) Delete a User <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | Delete a User and all their related data (problems, records, contact information and UserID) |
| Trigger: | User indicates they want to delete their User Account |
| Precondition:|  User logged in |
| Postcondition: | User’s UserID, contact information, problems and records are all removed from the database |
| Related Artifacts: | US 03.01.01, US 03.01.02, US 03.01.03 |
| Notes: | If the user is a Patient their problems, records, contact information and UserID are removed and they are forcibly unassigned from all providers, if user is a Provider then their contact info and UserID are removed (their UserID is invalidated and unavailable for reassignment).  All of their patients are unassigned from them as well. Their comment records remain in the system for posterity. |
| Note: | Delete function is on the provider story board but will be implemented for patient as well.  |
| Basic flow | 1. User clicks button to delete their profile <br> 2. System removes all User’s data from database and logs the User out <br> 3. User is shown Login/Signup screen | 

***

| Use case name: <a name="unassignpatient"></a> | 8) Unassign a Patient <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Provider |
| Goal:  | Provider removes a Patient from their list of Patients |
| Trigger: | Provider indicates they want to unassign a Patient |
| Precondition: |  Provider logged in | 
| Postcondition: | Patient is removed from the Provider’s list of Patients in the database |
| Related Artifacts: |  US 07.01.01 |
| Notes: | Does not appear in storyboard but will be implemented in the future. |
| Basic flow | 1. Provider selects Patient to unassign <br> 2. System remove Patient from Provider’s list of Patients in the database and list of Patients in “Browse Patients” is updated.  Provider is returned to "Browse Patients" use case. |
***

|Use case name: <a name="browseproblems"></a> | 9) Browse Problems <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | See all problems of a Patient (with filters available) |
| Trigger: | User indicates they want to see problems |
| Precondition: | User logged in |
| Postcondition: | See all problems (with filters) of a Patient |
| Related Artifacts: | US 01.02.01,US 07.01.02 |
| Basic flow | 1. System displays all problems related to a UserID (Patient UserID) based on filtering <br> 2. User can choose to select a problem -> go to use case “View a problem”. <br> If User is Patient, they can additionally add a new problem -> "Add a problem", delete a problem -> "Delete a problem", or edit a problem -> "Modify a problem" |
| Exception | 1. UserID has no problems associated. <br> 1.1 System Displays "No problems found" in list view. <br> 1.2 Go to 2 <br><br> 1 User adds query filter to narrow the search results <br> 1.1 System updates display to match filter requirements<br> 1.2 go to 2. <br><br> 1 User adds query filter and now no results match <br> 1.1 System updates display to say "No results match query" <br> 1.2 Go to 2. | 
***

| Use case name:  <a name="addproblem"></a> | 10) Add a Problem <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Create a problem |
| Trigger: | Patient indicates they want to create a problem in the "Browse problems" view |
| Precondition: | Patient logged in |
| Postcondition: | Problem created |
| Constraints: | title < 30 chars; description < 300 chars |
| Related Artifacts:  | US 01.01.01, US 01.01.02, US 01.01.03 |
| Basic flow | 1. Patient clicks button to create new problem <br> 2. System loads view for creating a problem with fields for title and description <br> 3. Patient inputs title, description <br> 4. System generates date, saves problem and its details into database and goes back to “Browse Problems” <br> Updates the listview in the "Brows Problems" view.|
| Exception | 3 Patient’s inputs violate a constraint <br> 3.1 System rejects inputs and informs User as to what constraint was violated. <br> 3.2 Go to 3 |

***

| Use case name: <a name="viewproblem"></a> | 11) View a problem <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | Displays all details about 1 problem |
| Trigger: | User indicates they want to view a problem |
| Precondition:  | User logged in, User specifies specific problem |
| Postcondition: | Show details about problem and list of record |
| Basic flow | 1. User clicks on a problem list item from list view <br> 2. System displays problem details (title, date, description, number of records) and its records <br> 3. User can interact with records to go to use case “View a Medical Record”.  <br> If they are a Patient, they can also trigger use cases “Modifying Medical Record” or "Delete Medical Record". |
***

| Use case name: <a name="modifyproblem"></a> | 12) Modify Problem <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | changes details of a problem |
| Trigger: |  Patient indicates they want to modify a problem |
| Precondition: | Patient logged in, problem selected |
| Postcondition: | Problem modified |
| Constraints: | title < 30 chars; description < 300 chars |
| Related Artifacts: | US 01.03.01, US 08.01.01 |
| Basic flow | 1. Patient edits title, date, description and hits save.<br> 2. System saves changed problem and its details into database.  Returns Patient to "Browse Problems". <br> Updates the listview in the "Browse Problems" view. |
| Exception | 1 Patient inputs violate constraint <br> 1.1 System rejects inputs with descriptive message about the violated constraint <br> 1.2 Go to 1 |

***

| Use case name: <a name="deleteproblem"></a> | 13) Delete a Problem <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Delete a problem of Patient |
| Trigger: | Patient indicates they want to delete a problem |
| Precondition: | Patient logged in, problem exists |
| Postcondition: | Problem and its related records are deleted from Patient's profile |
|  Related Artifacts:| US 01.04.01 |
| Basic flow | 1. Patient long clicks a problem to be deleted <br> 2. An edit and a delete button appears on the record list item. <br> 3. Patient clicks delete button. <br> 4. A popup confirmation dialog box opens. <br> 5. Patient clicks yes <br> 6. System deletes the problem and its related records from Patient profile in the database. <br> Problem list activity is updated.  Patient is returned to "Browse Problems" | 

***

| Use case name: <a name="browserecords"></a> | 14) Browse Records <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal:  | See all records associated with a problem of a Patient |
| Trigger: | User indicates they want to see records for a particular problem |
| Precondition: |  User logged in, selected a problem |
| Postcondition: |  See all records related  to a specific problem of a specific Patient |
|  Related Artifacts: | US 02.01.01 |
| Basic flow | 1. System displays all records related to a specific problem of a specific Patient <br> 2. User can choose to select a specific record -> go to use cases “View a Medical Record” | 

***

| Use case name: <a name="viewmedicalrecord"></a> | 15) View a Medical Record <img width=1000/> | 
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | Displays all details about 1 record |
| Trigger: | User indicates they want to view a record |
| Precondition: | User logged in, record exists |
| Postcondition: | Show details about record|
| Related Artifacts: | US 02.03.01,US 02.04.01,US 02.05.01,US 02.06.01, US 02.07.01, US 02.08.01, US 11.04.01, US 10.02.01, US 09.02.01 | 
| Basic flow | 1. System displays record (title, comment, date, description, geolocation, body photos, photos) <br> 2. User can choose to open map("View Geolocation") or display photo("View a Photo") .  <br> 3. System display map or photo according to User’s choice |

***

| Use case name: <a name="addmedicalrecord"></a> | 16) Create or Add Medical Record <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient 
| Goal:  | create a medical record and add it to a specific problem |
| Trigger: | Patient indicates they want to create a record |
| Precondition: | Patient logged in, know what they want to put in the medical record, problem exists |
| Postcondition: | Record created |
| Constraints: | number of photos, size of photo <  65536 bytes, number of body photos >= 2 | 
| Related Artifacts: | US 01.05.01, US 02.02.01, US 02.03.01,US 02.04.01,US 02.05.01,US 02.06.01, US 02.08.01, US 08.01.01, US 09.01.01, US 09.01.02, US 09.03.01, US 11.01.01, US 11.02.01, US 11.03.01 |
| Notes: | offline add  Open Issues|
| Basic flow | 1. Patient inputs geolocation, title, comment, body photos, photos <br> 2. System generates date, saves record and its details into database and returns user to "Browse Records". <br> Updates the listview in the "Browse Records" view. | 
| Exception | 1 Patient’s inputs violate constraint  <br> 1.1 System rejects inputs and notifies User as to which constraints were violated. <br> 1.2 Go to 1  | 

***


| Use case name: <a name="addcommentrecord"></a> | 17) Add Comment record <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Provider |
| Goal: | creates a medical record with only comment and add it to a problem |
| Trigger: | Provider specifies a problem and indicates that they want to create a comment record |
| Precondition: | Provider logged in, know what they want to put in the medical record, problem exists, record exists  |
| Postcondition: | Comment Record created |
| Related Artifacts: | US 07.01.03, US 02.07.01 |
| Basic flow | 1. Provider inputs comment <br> 2. System generates date, saves record, its comment to a specific problem into database.  <br> Returns to "Browse Records" | 

***


| Use case name: <a name="modifymedicalrecord"></a> | 18) Modify Medical Record <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | changes details of a record |
| Trigger: | Patient indicates a problem and that they want to modify a record |
| Precondition: | Patient logged in, know what they want to put in the medical record, problem exists, record exists |  
| Postcondition: | Record modified |
| Constraints:| number of photos, size of photo <  65536 bytes, number of body photos >= 2 |
| Related Artifacts: |US 01.05.01, US 02.02.01, US 02.03.01,US 02.04.01,US 02.05.01,US 02.06.01, US 02.08.01, US 08.01.01, US 09.01.01, US 09.01.02, US 09.03.01, US 11.01.01, US 11.02.01, US 11.03.01 | 
| Basic flow | 1. Patient edits geolocation, title, comment, body photos, photos <br> 2. System saves changed record, its details to a specific problem into database and returns  <br> Patient to "Browse Records". <br> Updates the listview in the "Browse Records" view. | 
| Exception | 1 Patient’s inputs violate constraint <br> 1.1 System rejects inputs <br> 1.2 Go to 1 |

***


| Use case name: <a name="deleterecord"></a> | 19) Delete a Record <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Delete a specific record on database|
| Trigger:| Patient clicks yes on confirmation dialog box|
| Precondition:| Patient logged in, know what they want to put in the medical record, problem exists, record exists |
| Postcondition:| Record deleted from database|
| Related Artifacts: |US 02.02.01|
| Basic flow| 1. Patient long clicks on record list item to be deleted. <br> 2. An edit and a delete button appears on the record list item. <br> 3. Patient clicks delete button. <br> 4. A popup confirmation dialog box opens. <br> 5. Patient clicks yes <br> 6. System deletes the record from Patient profile in the database <br> 7. Record list activity is updated | 


***


| Use case name: <a name="viewphoto"></a> | 20) View a Photo <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | Display records’ photos |
| Trigger: | User indicates they want to view photos for a specific record |
| Precondition: | User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition: | Show records’ photos |
| Related Artifacts: | US 02.06.01, US 09.02.01 |
| Basic flow | 1. System displays records’ photos in a slideshow view <br> 2. User indicates they have finished interacting with photos <br> 3. System returns User to "View a record"|
| Exception | 1. No photos to display <br> 1.1 System displays "No Photos" <br> 1.2 Go to 3. |
	
***

| Use case name: <a name="derp"></a> | 21) Delete a record’s photos <img width=1000/> |
| --------------| :----------------|
| Participating Actors:|  User (Patient) |
| Goal: | Delete a record’s photos |
| Trigger: | User indicates they want to delete a photo for a specific record |
| Precondition: | User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition: | Record’s photo deleted from database |
| Related Artifact: | US 09.02.01 |
| Notes: | Not in the story board but will be implemented in the future. |
| Basic flow | 1. User selects and delete a record’s photo <br> 2. System delete the photo from database. Updates record's view. |

***

| Use case name: <a name="arp"></a> | 22) Add a record’s photo <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Add record’s photo |
| Trigger: | Patient indicates they want to add photo to a specific record |
| Precondition: | Patient logged in, Patient specifies specific problem, specific record,  record exists |
| Postcondition: | Record’s photo added into database |
| Related Artifact: | US 02.06.01, US 09.01.01, US 09.01.02, US 09.03.01 |
| Basic flow | 1. Patient adds a record’s photo and hits save <br> 2. System add record’s photo into database. Updates record's view.|
| Exception| 1 Patient added more than 10 photos / Patient added a photo > 65536 bytes<br>1.1 If Patient added more than 10 photos -> System raises “Too many photos for a record” error; <br> If Patient added a photo > 65536 bytes -> System raises “Size of photo is too big” error <br> 1.2 Returns to 1 | 
***

| Use case name: <a name="vgl"></a> | 23) View geolocation <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User(Patient, Provider) |
| Goal: | view on a map location of a specific record |
| Trigger: | User indicates they want to view geolocation for specific record |
| Precondition: | User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition: | A marker that indicates where the records was recorded is displayed on the map |
| Related Artifacts: | US 10.02.01 |
| Basic flow | 1. System displays marker of record on map <br> 2. User indicates they have finished interacting with map <br> 3. System returns User to "View a record" | 
| Exception | 1. No geolocation to display <br> 1.1 System displays "No location set" <br> 1.2 Go to 3. |

***

| Use case name: <a name="agl"></a> | 24) Add geolocation <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User(Patient) |
| Goal: | add a map location to a specific record |
| Trigger: | User indicates they want to add geolocation for specific record |
| Precondition: | User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition: | Geolocation for specific record is saved into database |
| Related Artifacts: | US 10.01.01, US 02.03.01 |
| Basic flow | 1. User inputs map data <br> 2. System saves that map data into record and into database|

***
 
| Use case name: <a name="mgl"></a> | 25) Modify geolocation <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | modify a map location to a specific record |
| Trigger: | Patient indicates they want to modify geolocation for specific record |
| Precondition: | Patient logged in, Patient specifies specific problem, specific record, record exists |
| Postcondition: | Geolocation for specific record is saved into database |
| Related Artifacts: | US 08.01.01, US 10.01.01 |
| Basic flow | 1. Patient inputs modified map data and hits save <br> 2. System saves that modified map data into record and into database and returns Patient to "Modify a Record" |

***

| Use case name: <a name="dgl"></a> |26) Delete a Geolocation <img width=1000/>|
| --------------| :----------------|
| Participating Actors:| User (Patient) |
| Goal:| Delete a specific geolocation of a record on database|
| Trigger: |User indicates they want to modify geolocation  for specific record|
| Precondition: |User logged in, User specifies specific problem, specific record,  record exists|
| Postcondition:| Geolocation for specific record is deleted from database|
| Related Artifacts:| US 02.03.01|
| Notes: |Not included in the storyboard, will be implemented in the future.|
| Basic flow| 1. System removes specific record’s specific geolocation from database.Updated the record's view. |
***

| Use case name: <a name="vbl"></a> | 27) View a Body location <img width=1000/>|
| --------------| :----------------|
| Participating Actors: |User (Patient, Provider)|
| Goal: |Display body location data for a specific record|
| Trigger:| User indicates they want to view a body location data for a specific record|
| Precondition: |User logged in, User specifies specific problem, specific record,  record exists|
| Postcondition: |Show  body location data|
| Related Artifacts: |US 02.04.01,US 11.02.01, US 11.04.01|
| Basic flow | 1. System displays body location data <br> 2. User indicates they have finished interacting with body locations <br> 3. System returns User to "View a record" | 
***

| Use case name: <a name="mbl"></a> | 28) Modify a Body location <img width=1000/> |
| --------------| :----------------|
| Participating Actors:| Patient |
| Goal:| Modify a record’s body location data  for a specific record |
| Trigger:| User indicates they want to modify body location data  for a specific record |
| Precondition:| User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition:| Modifies body location data and saves into database |
| Related Artifacts:| US 02.04.01,US 08.01.01| 
| Basic flow  | 1. Patient modifies body location data and hits save <br> 2. System saves modified body location data for a specific record into database and returns Patient to "Modify a Record". Updates the record's view. | 
***

| Use case name: <a name="abl"></a> | 29) Add a Body location <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Add a record’s body location data  for a specific record |
| Trigger: | User indicates they want to add body location data  for a specific record |
| Precondition: | User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition: | Add body location data and saves into database |
| Related Artifacts: | US 02.04.01, US 11.02.01, US 11.03.01 |
| Basic flow | 1. Patient add body location data <br> 2. System saves body location data  for a specific record  into database | 
| Exceptions | 1. Patient did not input 2 or more body location pictures <br> 1.1 System raises error “Body location data should have at least 2 body location pictures”, go to 1 <br><br> 1. Patient did not input front and back body location photos <br> 1.1  System raises error “Body location data should have at least front and back pictures”, go to 1 | 
***

| Use case name: <a name="deletebody"></a>  | 30) Delete a Body location data <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient) |
| Goal: | Delete a specific body location data for a specific record |
| Trigger: | User indicates they want to delete body location data of for a specific record |
| Precondition: | User logged in, User specifies specific problem, specific record,  record exists |
| Postcondition: | Delete body location data  from database |
| Related Artifacts: | US 02.04.01 |
| Notes: | Not included in the storyboard, will be implemented in the future. |
| Basic flow | 1. System removes body location for a specific record data from database. Updates record's view. |

***

| Use case name: <a name="search"></a> | 31) Search <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | Queries all relevant problems and records that match search terms |
| Trigger: | User inputs their search terms and search |
| Precondition:|  User logged in |
| Postcondition: | Display all problems and records matching search terms |
| Related Artifacts: | US 04.01.01, US 04.02.01, US 04.02.02 |
| Basic flow | 1. User inputs search terms <br> 2. System displays all problems and records matching search terms |
| Exception | 1 User’s inputs does not match any problems or records <br> 1.1 System raises “no results” | 
***	 

| Use case name: <a name="notif"></a> | 32) Notification <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | notifies Patient to create a new record  |
| Trigger: | alarm |
| Precondition: | specified time for alarm |
| Postcondition: | Patient was reminded |
| Related Artifacts: | US 02.09.01 |
| Basic flow | 1. System sets off alarm, creates push notification <br> 2. User clicks on notification, go to -> User case “Create or Add Medical Record” |
***


| Use case name: <a name="ssp"></a> | 33) Show Slideshows Photos For A Problem <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User (Patient, Provider) |
| Goal: | Displays all photos for a problem |
| Trigger: | User indicates which problem they want to see photos for |
| Precondition: | User logged in, User specifies specific problem, problem exists |
| Postcondition: | Display all photos for that problem in a slide show |
| Related Artifacts: | US 02.10.01 |
| Basic flow | 1. System displays all all photos for that problem in a slide show <br> 2. User decides exit out of slideshow. <br> 3. System displays "View a Problem." | 
| Exception | 1. No photos to display <br> 1.1 System displays "No Photos" <br>1.2 Go to 3 | 

***

| Use case name: <a name="viewgeoprob"></a> | 34) View All Geolocation of All Records in A Problem <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | User(Patient, Provider) |
| Goal: | view on a map locations of all records associated with a problem |
| Trigger: | User indicates they want to view a problem's geolocations |
| Precondition: | User logged in, User specifies specific problem, problem exists |
| Postcondition: | Multiple markers that indicates records' locations for a specific problem |
| Related Artifacts: | US 10.03.01 |
| Basic flow | 1. User viewing problem and clicks on "View all Records on Map" button <br> 2. System displays a marker on a map for for all records in the problem<br> 3. User exits out of map  <br> 4. System displays "View Problem". |
| Exception |1. No geolocation to display <br> 1.1 System displays "No Geolocation Set" <br> 1.2 Go to 4. |
***

| Use case name: <a name="ana"></a> | 35) Add Notification Alarm <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Patient set up a notification alarm. |
| Trigger: | Patient indicates they want an alarm |
| Precondition: | Patient logged in, Problem selected  |
| Postcondition: | Notification alarm set |
| Related Artifacts: | US 02.09.01 |
| Basic flow | 1. System opens alarm clock and prompts Patient to enter time. <br> 2. Patient sets time and recurrence of notification. <br> 3. System adds notification to database, updates and displays "Browse Notifications Alarms."  |
***

| Use case name: <a name="deletenotification"></a> | 36) Delete Notification <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient |
| Goal: | Patient deletes a notification alarm. |
| Trigger: | Patient indicates they want to delete an alarm |
| Precondition: | Patient logged in, Problem selected  |
| Postcondition: | Notification alarm deleted | 
| Related Artifacts: | US 02.09.01 | 
| Basic flow | 1. Patient selects alarm to be deleted. <br> 2. System deletes alarm, updates database and "Browse Notification Alarms" view.|
***

| Use case name: <a name="bna"></a> | 37) Browse Notification Alarms <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient | 
| Goal: | Patient browses notification alarms for a problem |
| Trigger: | Patient indicates they want to browse notification alarms for a problem |
| Precondition: | Patient logged in, Problem selected  |
| Postcondition: | Notification alarms displayed |
| Related Artifacts: | US 02.09.01 |
| Basic flow | 1. System displays notification alarms for problem selected <br>2. Patient is able to add, modify or delete an alarm |
| Exception| 1 No alarm set for problem <br> 1.1 System displays "No alarm set for problem" <br> 1.2 Go to 2 |

***

| Use case name: <a name="mna"></a> | 38) Modify Notification Alarm <img width=1000/> |
| --------------| :----------------|
| Participating Actors: | Patient  |
| Goal: | Patient modifies a notification alarm. |
| Trigger: | Patient indicates they want to modify an alarm |
| Precondition: | Patient logged in, Problem selected , notification alarm selected |
| Postcondition: | Notification alarm updated |
| Related Artifacts: | US 02.09.01 |
| Basic flow | 1. System opens alarm clock and prompts Patient to enter time. <br> 2. Patient sets time and recurrence of notification. <br> 3. System updates notification to database, updates and displays "Browse Notifications." |
***

