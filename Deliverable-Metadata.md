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

### Geographic
 - Scope 
 - Countries _(Array"String") ISO 3166-1 alpha-2_
 - Regions _(Array"String") UN M.49 code_
```json
  "geographicScope": "",
  "countries": [
    ""
  ],
  "regions": [
    ""
  ],
```
### CGIAR Cross-cutting Markers
```json
  "crossCuttingIssues": {
    "gender": "",
    "youth": "",
    "capDev": "",
    "climateChange": ""
  },
```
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