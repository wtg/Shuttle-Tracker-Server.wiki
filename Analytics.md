# Metadata Tracked
- **Number of people who opt into/out of analytics**
   - Opt out may be difficult/impossible to implement, but we can get a pretty reliable number for how many people opted into analytics.
   - Upon opting in, each user is given a unidentifiable UUID so we can keep track of their preferences/ data
- **Number of users on each platform** (who opted into analytics)
   - Each user’s data will have a field for “platform” which includes their platform (Web/iOS/Android) 
   - Some data/settings are different per platform 
- **OS Version**
   - Ex: iOS 14.3
- **Percent of people who have x settings on**
   - Ex: ppl who have dark theme on, or colorblind mode
   - Will be different for each platform, since some have settings that others do not. 
- **Percent of people who have used “Board Bus” ever**
   - Each person’s data will have a boolean: has used “Board Bus”. It will turn on when someone has successfully used the feature. It won’t even reset.
- **Average number of times “Board Bus” is used per month**
   - One value including people who never used it this month
   - One value only including people who have at least one board bus
   - Every month, everyone’s values are reset to 0 (But first we’ll record the data somewhere for posterity) (Or make this an array/list and add new indexes for each month)

# Sample JSON for Analytics

## iOS
```
{
    "userID": "35a9c479-98f8-418f-a1c5-1b49b624100d",
    "dateSent": "2022-02-15",
    "platform": "iOS",
    "version": "15.3.1",
    "settings":{
       "colorBlindMode":false,
       "darkMode":null
    },
    "usedBoard": true,
    "timesBoarded": 3
}
```

## Android
```
{
    "userID":"f7d3b53b-829b-4888-8d12-ad32de71f9c3",
    "dateSent": "2022-02-15",
    "platform":"Android",
    "version":"12.0",
    "settings":{
       "colorBlindMode":false,
       "darkMode":null
    },
    "usedBoard":true,
    "timesBoarded":3
 } 
```
## Web
```
{
    "userID":"dbf2798f-c3d7-4b17-8cde-606012a8826e",
    "dateSent": "2022-02-15",
    "platform":"Web",
    "version":"Chrome",
    "settings":{
       "colorBlindMode":false,
       "darkMode":true
    },
    "usedBoard":false,
    "timesBoarded":0
 }
```
## Notes
- UUID will be generated at the client end and should be consistent for each user (it stays the same for the same user).
- Since Web lacks the board bus feature, all stats regarding that will be false or 0.
- Date will be according to ISO 8601
- dateSent is the date the data was recorded. Time is not necessary and should not be sent. 
- Version on Web will just be the browser. (i.e. Chrome, Firefox, Edge, Opera)(Find a way to standardize this later)
- usedBoard means that board bus was used at any time (even before a month)

# Analytics: Server-side Handling
When we get a submission, how do we handle it?

Given the following sample submission:
```
{
    "userID": "35a9c479-98f8-418f-a1c5-1b49b624100d",
    "dateSent": "2022-02-15",
    "platform": "iOS",
    "version": "15.3.1",
    "settings":{
       "colorBlindMode":false,
       "darkMode":null
    },
    "usedBoard": true,
    "timesBoarded": 3
 }
```
Check current database for the userID

If the UUID exists ⇒ Update the entry for that userID
Else ⇒ Create new entry for that userID

Metadata(stats) will be calculated automatically as per "Metadata Tracked" at the end of each month. 

## At the end of each month:
Record metadata and store somewhere else
Set everyone’s “timesBoarded” = 0
If dateSent is older than 6 months, delete the entry from database (to prevent the bloat of inactive users) (We can change time based on need)

^ This should also be handled on the client end, when you send new info and the last date sent was last month or further back, set times boarded to 0 (or 1 if they boarded)

– This is incomplete as of now –




