### Deliverable general information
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
Property| Format | Control List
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

### Publication Metadata
```json
  "volume": "",
  "issue": "",
  "pages": "",
  "publisher": "",
  "isISI": true,
```
Property| Format | Control List
--- | ---  | ---
Volume| String | No
Issue| String | No
Pages| String | No
ISI| Boolean| No

### Geographic Scope
```json
  "geographicScope": "",
  "countries": [
    ""
  ],
  "regions": [
    ""
  ],
```
Property| Format | Control List
--- | ---  | ---
Geographic Scope | Number | *Pending*
Countries | String | ISO 3166-1 alpha-2 *Pending*
Regions | String | UN M.49 code *Pending*

### CGIAR Cross-cutting Markers
```json
  "crossCuttingIssues": {
    "gender": "",
    "youth": "",
    "capDev": "",
    "climateChange": ""
  },
```
Property| Format | Control List
--- | ---  | ---
Geographic Scope | Number | IATI Standard
Countries | String | ISO 3166-1 alpha-2 
Regions | String | UN M.49 code

### Patent or PVP 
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

### Participants & Trainees 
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