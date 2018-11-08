## Deliverable general information
```json
 "title": "",
 "description": "",
 "citation": "",
 "publicationDate": "",
 "languages": [ 
   "" 
  ],
 "keywords": [
    ""
  ],
 "handle": "",
 "doi": "",
 "authors": [
    {
      "lastName": "",
      "firstName": "",
      "orcidId": ""
    }
  ],
 "isOpenAccess": true,
 "rights": "",
```
Name | Format | Control List
--- | ---  | ---
Title | String | No
Description | String | No
Citation | String | No
Publication | Date Date | No
Language | Array"String" | ISO 639-1 Code
Keywords | Array"String" | No
Handle http://hdl.net/ | String | No
DOI https://www.doi.org/ | String | No
Authors | Array"Author" | No
Is OpenAccess | Boolean | No
Licence | String | *Pending*

## Publication Metadata
```json
  "volume": "",
  "issue": "",
  "pages": "",
  "publisher": "",
  "isISI": true,
```
Name | Format | Control List
--- | ---  | ---
Volume| String | No
Issue| String | No
Pages| String | No
ISI| Boolean| No

## Geographic Scope
```json
  "geographicScope": "",
  "countries": [
    ""
  ],
  "regions": [
    ""
  ],
```
Name | Format | Control List
--- | ---  | ---
Geographic Scope | Number | *Pending*
Countries | Array"String" | ISO 3166-1 alpha-2
Regions | Array"String" | UN M.49 code *Pending*

## CGIAR Cross-cutting Markers
```json
  "crossCuttingIssues": {
    "gender": "",
    "youth": "",
    "capDev": "",
    "climateChange": ""
  },
```
Name | Format | Control List
--- | ---  | ---
Cross-Cutting Issues | Number | CGIAR Cross-Cutting Markers


## Patent or PVP 
```json
  "patentOrPVPInformation": {
    "applicants": "",
    "type": "",
    "title": "",
    "patentInfo": {
      "patentTypeFilling": "",
      "patentStatus": "",
      "patentType": ""
    },
    "pvpInfo": {
      "varietyName": "",
      "status": "",
      "country": "",
      "appRegNumber": "",
      "breederCrop": ""
    },
    "fillingDate": "",
    "registrationDate": "",
    "expiryDate": "",
    "additionalInformation": "",
    "registrationLink": "",
    "publicCommunication": ""
  },
```
Property | Name | Format | Control List
--- | ---  | --- | ---
`applicants`| Applicant(s) / owner(s) (Center or partner) | String | No
`type` | Type | String | [ "Patent", "PVP" ]
`title` | Title | String | No
`patentInfo.patentTypeFilling` | Type of filling | Number | *Pending*
`patentInfo.patentStatus` | Patent Status | Number | *Pending*
`patentInfo.patentType` | Patent Type| String | [ "Application", "Registration" ]
`pvpInfo.varietyName` | Variety name | String | No
`pvpInfo.status` | Status | Number | IATI Status *Pending*
`pvpInfo.country` | Country | Number | ISO 3166-1 alpha-2
`pvpInfo.appRegNumber` | Application/registration number | Number | No
`pvpInfo.breederCrop` | Breeder and crop | String | No
`fillingDate` | Date of filling | String | No
`registrationDate` | Date of registration/Grant | String | No
`expiryDate` | Date of Expiry / renewal | String | No
`additionalInformation` | Additional information | String | No
`registrationLink` | Link of published application/ registration | String | No
`publicCommunication` | Public communication relevant to the application/registration | String | No


## Participants & Trainees 
```json
  "participantsTraineesInformation": {
    "eventActivityName": "",
    "activityType": "",
    "academicDegree": "",
    "numberParticipants": "",
    "numberFemales": "",
    "participantType": ""
  }
```
Property | Name | Format | Control List
--- | ---  | --- | ---
`eventActivityName`| Event/Activity name | String | No
`activityType`| Type of Activity | Number | *Pending*
`academicDegree`| Academic Degree | String| No
`numberParticipants`| Total number of participants | Number | No
`numberFemales`| Number of females | Number | No
`participantType`| Type of Participant(s) | Number | *Pending*



