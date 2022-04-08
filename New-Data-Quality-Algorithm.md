# What's New:
* Data quality will be determined by time, instead of by source (originally, user data is green and bus GPS data is red)
* Data source is not a factor at all, as in user data will be treated no differently from bus GPS data
* Quality is stored in a float from 0.0 to 1.0

# For Clients: What You Need To Know
* Highest Quality is 1.0
* After 3 minutes it is red (0.4)
* After 5 minutes data is deemed lowest quality (0.0)
* Quality formula:
`Quality = 1 - (seconds elapsed/5*60)`