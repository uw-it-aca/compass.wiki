
# Compass v2 Database
*Documentation last updated 11/2/23 targting database migration rev 0012.*
## Connecting to the Database
The Compass v2 database is a PostgreSQL 13 database, connections can be made from the command line psql client or any number of other database clients, some examples below.  Connections must come from an UW IP, either through a workstation located on campus or via the [Husky OnNet](https://itconnect.uw.edu/tools-services-support/networks-connectivity/husky-onnet/) VPN client.
### Connecting with PSQL
[psql](https://www.postgresql.org/docs/current/app-psql.html) is a terminal-based front-end to PostgreSQL.

    psql -h [database IP address] -U [username] -d compass-prod

### Connecting with DBeaver
[DBeaver](https://dbeaver.io/) is free and open source universal database tool for developers and database administrators.  Windows, Mac OS X, and Linux are supported.

 1. Add a new database connection (Database > New Database Connection)
 2. Select PostgreSQL
 3. Enter the database configuration
```
    Connect by: Host
    Host: [database IP address]
    Database: compass-prod
    Port: 5432
    Authentication: Database Native
    Username: [username]
    Password: [password]
```
 4. Click Finish
### Connecting with Microsoft Access
 1. Install the latest [psqlodbc drivers](https://www.postgresql.org/ftp/odbc/versions/msi/)
 2. Open the Windows ODBC Data Source Administrator tool
 3. Under User DSN click Add
 4. Select PostgreSQL Unicode
 5. Enter the database configuration
```
    Data Source: [name this data source]
    Server: [database IP address]
    Database: compass-prod
    Port: 5432
    User Name: [username]
    Password: [password]
```
6. Click OK
7. In Microsoft Access navigate to the External Data ribbon and select New Data Source > From Other Sources > ODBC Source
8. Select "Link to the data source by creating a linked table"
9. Under the Machine Data Source tab select the data source you created above and select OK
10. Select all of the public.compass_* tables and click OK 
11. You should see the linked tables appear under All Access Objects and be able to access their data

## Tables

- [compass_accessgroup](#compass_accessgroup)
- [compass_affiliation](#compass_affiliation)
- [compass_appuser](#compass_appuser)
- [compass_cohort](#compass_cohort)
- [compass_contact](#compass_contact)
- [compass_contact_access_group](#compass_contact_access_group)
- [compass_contact_contact_topics](#compass_contact_contact_topics)
- [compass_contactmethod](#compass_contactmethod)
- [compass_contacttopic](#compass_contacttopic)
- [compass_contacttype](#compass_contacttype)
- [compass_eligibilitytype](#compass_eligibilitytype)
- [compass_student](#compass_student)
- [compass_studentaffiliation](#compass_studentaffiliation)
- [compass_studentaffiliation_cohorts](#compass_studentaffiliation_cohorts)
- [compass_studenteligibility](#compass_studenteligibility)
- [compass_studenteligibility_eligibility](#compass_studenteligibility_eligibility)
- [compass_visit](#compass_visit)
- [compass_visittype](#compass_visittype)

## Table Details
### <a name="compass_accessgroup">compass_accessgroup</a>
AccessGroups manage their Affiliation, ContactTopic, ContactType, and ContactMethod lists. AccessGroup membership is defined externally in UW groups (Astra) and determined for a AppUser at login.
Access groups for the app are created in the Django Admin. The access_group_id is the prefix of the uw-groups (user and manger) that it is affiliated with.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name|character varying(50)||
|access_group_id | character varying(50) | | 

### <a name="compass_affiliation">compass_affiliation</a>
Departmental/Group Affiliation  (e.g. CAMP, TRIO, SSS, Champions, IC Eligible)

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name| character varying(50) | | 
|slug| character varying(50) | | 
|active| boolean | | 
|editable| boolean  | | 
|access_group_id | integer| Foreign key to [compass_accessgroup](#compass_accessgroup)| 

### <a name="compass_appuser">compass_appuser</a>
User of the app that content, such as contacts, is associated with.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|uwnetid| character varying(50) | | 


### <a name="compass_cohort">compass_cohort</a>
Cohort to which a student can be assigned.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|start_year| smallint | | 
|end_year| smallint | | 

### <a name="compass_contact">compass_contact</a>
A contact/appointment with a student. For OMAD contacts are generated via the automated check-in system and updated by advisers, or created manually by advisers.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|noshow| boolean | | 
|notes| text | | 
|actions| text | | 
|source| character varying(50)| | 
|created_date | timestamp with time zone| | 
|app_user_id| integer| Foreign key to [compass_appuser](#compass_appuser)|  
|contact_type_id | integer| Foreign key to [compass_contacttype](#compass_contacttype)|  
|student_id | integer| Foreign key to [compass_student](#compass_student)|  
|checkin_date | timestamp with time zone| | 
|contact_method_id | integer| Foreign key to [compass_contactmethod](#compass_contactmethod)|  



### <a name="compass_contact_access_group">compass_contact_access_group</a>
Bridge table between [compass_contact](#compass_contact) and [compass_accessgroup](#compass_accessgroup)

|Column|Type|Notes|
|--|--|--|
|id|integer||
|contact_id| integer | Foreign key to [compass_contact](#compass_contact)| 
|accessgroup_id| integer  | Foreign key to [compass_accessgroup](#compass_accessgroup)| 

### <a name="compass_contact_contact_topics">compass_contact_contact_topics</a>
Bridge table between [compass_contact](#compass_contact) and [compass_contacttopic](#compass_contacttopic)

|Column|Type|Notes|
|--|--|--|
|id|integer||
|contact_id| integer |Foreign key to [compass_contact](#compass_contact)| 
|contacttopic_id| integer  |Foreign key to [compass_contacttopic](#compass_contacttopic)| 

### <a name="compass_contactmethod">compass_contactmethod</a>
The method used in the contact. These are created for a given access group by the access group managers. Examples include Telephone, In-Person, and Video Conference.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name| character varying(50) | | 
|slug| character varying(50) | | 
|active| boolean | | 
|editable| boolean  | | 
|access_group_id | integer| Foreign key to [compass_accessgroup](#compass_accessgroup)|  

### <a name="compass_contacttopic">compass_contacttopic</a>
Topics discussed with a student. These are created for a given access group by the access group managers. Examples include Add/Drop Class, Join/Affiliate, Academic Difficulties, Hardship Withdrawl, Internships, Research Opportunities, Graduate Professional School, and Testing/Assessment.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name| character varying(50) | | 
|slug| character varying(50) | | 
|active| boolean | | 
|editable| boolean  | | 
|access_group_id | integer| Foreign key to [compass_accessgroup](#compass_accessgroup)|  

### <a name="compass_contacttype">compass_contacttype</a>
Type of contact with a student. These are created for a given access group by the access group managers. Examples include Quick Question, Appointment, and Workshop.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name| character varying(50) | | 
|slug| character varying(50) | | 
|active| boolean | | 
|editable| boolean  | | 
|access_group_id | integer| Foreign key to [compass_accessgroup](#compass_accessgroup)|  

### <a name="compass_eligibilitytype">compass_eligibilitytype</a>
A service or resource that is available to students

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name| character varying(50) | | 
|slug| character varying(50) | | 
|editable| boolean  | | 
|access_group_id | integer| Foreign key to [compass_accessgroup](#compass_accessgroup)|  

### <a name="compass_student">compass_student</a>
The student model is used to associate app data to a student. In this app only system_key is stored as it provides a unique key that is used to request student information from the PDS. Besides system-key, no student information is ever stored in the app, all student data is fetched directly from the PDS since it is kept up to date via automated jobs.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|system_key| character varying(50) | | 

### <a name="compass_studentaffiliation">compass_studentaffiliation</a>
Affiliation assigned to a student

|Column|Type|Notes|
|--|--|--|
|id|integer||
|date| date | | 
|actively_advised| boolean | | 
|affiliation_id| integer | Foreign key to [compass_affiliation](#compass_affiliation)|  
|student_id| integer  | Foreign key to [compass_student](#compass_student)|  

### <a name="compass_studentaffiliation_cohorts">compass_studentaffiliation_cohorts</a>
Bridge table between [compass_cohort](#compass_cohort) and [compass_studentaffiliation](#compass_studentaffiliation)

|Column|Type|Notes|
|--|--|--|
|id|integer||
|studentaffiliation_id| integer | Foreign key to [compass_studentaffiliation](#compass_studentaffiliation)| 
|cohort_id| integer  | Foreign key to [compass_cohort](#compass_cohort)| 

### <a name="compass_studenteligibility">compass_studenteligibility</a>
Services and resources for which a Student is provided access

|Column|Type|Notes|
|--|--|--|
|id|integer||
|student_id| integer  | Foreign key to [compass_student](#compass_student)|  

### <a name="compass_studenteligibility_eligibility">compass_studenteligibility_eligibility</a>
Bridge table linking compass_studenteligibility to compass_eligibilitytype

|Column|Type|Notes|
|--|--|--|
|id|integer||
|studenteligibility_id| integer | Foreign key to [compass_studenteligibility](#compass_studenteligibility)|  
|eligibilitytype_id| integer | Foreign key to [compass_eligibilitytype](#compass_eligibilitytype)|  


### <a name="compass_visit">compass_visit</a>
Student interaction with service

|Column|Type|Notes|
|--|--|--|
|id|integer||
|course_code| character varying(64) | | 
|checkin_date| timestamp with time zone | | 
|checkout_date| timestamp with time zone | | 
|access_group_id| integer  | Foreign key to [compass_accessgroup](#compass_accessgroup)|  
|student_id| integer  | Foreign key to [compass_student](#compass_student)|  
|visit_type_id| integer  | Foreign key to [compass_visittype](#compass_visittype)|  

### <a name="compass_visittype">compass_visittype</a>
Type of student visit. These are created for a given access group by the access group managers. Examples include IC Drop-In Tutoring and and IC Workshop.

|Column|Type|Notes|
|--|--|--|
|id|integer||
|name| character varying(50) | | 
|slug| character varying(50) | | 
|editable| boolean | | 
|access_group_id| integer  | Foreign key to [compass_accessgroup](#compass_accessgroup)|  
