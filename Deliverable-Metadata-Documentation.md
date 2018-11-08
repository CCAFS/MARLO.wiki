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
`handle` | [Handle](http://hdl.net/) | String | No
`doi` | [DOI](https://www.doi.org/) | String | No
`isOpenAccess` | Is OpenAccess | Boolean | No
`rights` | Licence | String | [MARLO 2.4.2 Licenses](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=906350830)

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
`author.orcidId` | [ORCID](https://orcid.org/) | String | No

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
`geographicScope` | Geographic Scope | Number | [MARLO 2.2.1 Geographic scope](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=2087296641)
`countries` | Countries | Array"String" | ISO 3166-1 alpha-2
`regions` | Regions | Array"String" | [MARLO 2.2.2 SMO Regions](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=1914557290)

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
`gender` | Gender | Number | [MARLO 3.1 CGIAR Cross-cutting markers](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=364639098)
`youth` | Youth | Number | [MARLO 3.1 CGIAR Cross-cutting markers](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=364639098)
`capDev` | Capacity Development | Number | [MARLO 3.1 CGIAR Cross-cutting markers](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=364639098)
`climateChange` | Climate Change | Number | [MARLO 3.1 CGIAR Cross-cutting markers](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=364639098)


## Intellectual Assets
This information comes up since the [Annual Report 2017 Template](https://drive.google.com/file/d/1eqeL2mxJz3WotrlVY149OnhsR9lYe2ue/view) in Table E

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
`patentInfo.patentTypeFilling` | Type of filling | Number | [MARLO 3.10 Patent type of filling](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=1780737045)
`patentInfo.patentStatus` | Patent Status | Number | [MARLO 3.11 Patent status](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=787817767)
`patentInfo.patentType` | Patent Type| String | [ "Application", "Registration" ]
`pvpInfo.varietyName` | Variety name | String | No
`pvpInfo.status` | Status | Number | [MARLO 2.4.1 Statuses](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=596173955)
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
This information is part of the CGIAR Common Reporting Indicators - [#C3 + #C4](https://docs.google.com/document/d/1Kd_28Gz1rk9iU4-rfnWebJbPNE7GO9tsWxY3KULkstc/edit)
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
`activityType`| Type of Activity | Number | [MARLO 3.8 Type of activities/trainings](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=907222148)
`academicDegree`| Academic Degree (e.g PhD, Masters, Other ) | String | No
`numberParticipants`| Total number of participants | Number | No
`numberFemales`| Number of females | Number | No
`participantType`| Type of Participant(s) | Number | [MARLO 3.4 Type of participants](https://docs.google.com/spreadsheets/d/1Cg2LGETlPoKczm68Ond1spdvOPg2dTjJLgIW0PJ4qR0/edit#gid=1862819399)



