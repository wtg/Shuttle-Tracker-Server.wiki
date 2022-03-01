# Shuttle Tracker Analytics

## Metadata we would like to track(along with required data for it):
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


