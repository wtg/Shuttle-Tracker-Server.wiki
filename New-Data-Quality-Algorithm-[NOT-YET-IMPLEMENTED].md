# What's New:
* Data quality will be determined by time, instead of by source (originally, user data is green and bus GPS data is red)
* Data source is not a factor at all, as in user data will be treated no differently from bus GPS data
* Quality is stored in a float from 0.0 to 1.0

# For Clients: What You Need To Know
* Highest Quality is 1.0 (Displayed green 🟩)
* Low Quality is 0.4, after 3 minutes (Displayed red 🟥)
* After 5 minutes data is deemed lowest quality (0.0)
* Quality formula:
`Quality = 1 - (seconds elapsed/5*60)`
* Clients can choose how to display color, either a gradient as quality decreases, or as strictly red or green.

# For Server: What Will Change
* When submitting a location to clients, don't average location based on data points, just return the newest data (data with the highest quality)
* Quality will be updated every 10 seconds
* [See issue](https://github.com/wtg/Shuttle-Tracker-Server/issues/9)