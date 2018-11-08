## Deliverable general information
```json
 "title": "",
 "description": "",
 "citation": "",
 "publicationDate": "",
 "languages": [ "" ],
 "keywords": [ "" ],
 "handle": "",
 "doi": "",
 "isOpenAccess": true,
 "rights": "",
```
Property | Name | Format | Control List
--- | --- | ---  | ---
`title` | Title | String | No
`description` | Description | String | No
`citation` | Citation | String | No
`publicationDate` | Publication | Date Date | No
`languages` | Languages | Array"String" | ISO 639-1 Code
`keywords` | Keywords | Array"String" | No
`handle` | Handle http://hdl.net/ | String | No
`doi` | DOI https://www.doi.org/ | String | No
`isOpenAccess` | Is OpenAccess | Boolean | No
`rights` | Licence | String | *Pending*

## Authors
```json
 "authors": [
    {
      "lastName": "",
      "firstName": "",
      "orcidId": ""
    }
  ],
```
Property | Name | Format | Control List
--- | --- | ---  | ---
`authors` | Authors | Array"Author" | No
`author.lastName` | Last Name | String | No
`author.firstName` | First Name | String | No
`author.orcidId` | ORCID https://orcid.org/ | String | No

## Publication Metadata
```json
  "volume": "",
  "issue": "",
  "pages": "",
  "publisher": "",
  "isISI": true,
```
Property | Name | Format | Control List
--- | --- | ---  | ---
`volume` | Volume| String | No
`issue` | Issue| String | No
`pages` | Pages| String | No
`publisher` | Journal/ Publisher name | String | No
`isISI` | If the journal article is an ISI publication | Boolean | No

## Geographic Scope
```json
  "geographicScope": "",
  "countries": [ "" ],
  "regions": [ "" ],
```
Property | Name | Format | Control List
--- | --- | ---  | ---
`geographicScope` | Geographic Scope | Number | *Pending*
`countries` | Countries | Array"String" | ISO 3166-1 alpha-2
`regions` | Regions | Array"String" | UN M.49 code *Pending*

## CGIAR Cross-cutting Markers
```json
  "crossCuttingIssues": {
    "gender": "",
    "youth": "",
    "capDev": "",
    "climateChange": ""
  },
```
Property | Name | Format | Control List
--- | --- | ---  | ---
`gender` | Gender | Number | CGIAR Cross-Cutting Markers
`youth` | Youth | Number | CGIAR Cross-Cutting Markers
`capDev` | Capacity Development | Number | CGIAR Cross-Cutting Markers
`climateChange` | Climate Change | Number | CGIAR Cross-Cutting Markers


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



