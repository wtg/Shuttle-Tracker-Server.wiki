Shuttle Tracker is free and open-source, and we welcome the development of third-party clients. We provide a comprehensive API that third-party developers can use to build full-featured unofficial clients. You can do almost whatever you want if you host your own server instance, but if you want to use any of our first-party server instances (https://shuttletracker.app, https://staging.shuttletracker.app, and https://shuttles.rpi.edu), then you must follow some basic rules to ensure a good user experience.

Note that hosting your own server instance does **not** exempt you from these rules if you configure it to pull data from our first-party server instances. In this scenario, your server instance acts as a “client” from the perspective of our server instances, and all downstream clients must still comply with our rules.

## Rules
1. Client apps on mobile platforms must support crowd-sourcing.  
  a. There must be prominent buttons that the user can tap when they board a bus and then when they leave it.  
  b. The app must ask the user for the numeric identifier of the specific bus that they boarded before sending any location data to the server.  
  c. The session identifier must be set to a random UUID when the user first taps the button that indicates that they just boarded a bus.  
  d. The session identifier must remain the same across all data submissions until the user taps the button that indicates that they just left a bus.  
  e. The app must send location data at least every 5 seconds on average in normal usage starting when the user confirms the bus identifier.  
  f. The app must stop sending location data when the user taps the button that indicates that they just left a bus.  
  g. The app must continue to send location data in the background, even when it’s not visible on the device’s screen.
2. Client apps on non-mobile platforms must **not** support crowd-sourcing.
3. Client apps must display announcements from the server in a prominent manner.  
  a. The app must respect the schedule type for each announcement.  
  b. The app must respect the start and end times for each announcement, where applicable.
4. Client apps must contribute to Community Milestones, where applicable.  
  a. The app must show a detailed list of all current milestones, with visual progress bars indicating the community’s progress towards the current stage of each milestone.  
  b. The app must send a request to the server to increment a milestone whenever its incrementation criterium is met.
5. All clients must include prominent, direct links to the official Shuttle Tracker apps.
6. All clients must clearly indicate that they’re unofficial and not endorsed by the Shuttle Tracker project.

These rules are subject to change as we update the API in the future. All clients must be updated in a reasonably timely manner to comply with any changes to the rules. We’ll attempt to provide reasonable notice to third-party developers prior to any significant changes. If you ever have any problems with or questions about the API, then make sure to file an issue in this GitHub repository.

We’ll eventually require cryptographic authentication to access most of our API endpoints. We’ll work with third-party developers to ensure that their apps can be properly authenticated.

Feel free to reuse the code from any of our active repositories in compliance with those repositories’ respective licenses. Note that most of our code is licensed under the Mozilla Public License 2.0, which prohibits the redistribution of our code under other licenses. This means that you can’t use our code in apps that you publish on most app stores, including Apple’s App Store as well as the Google Play Store, unless it’s just one component of a larger, original work. You can, however, use our code as a reference implementation to guide your own work that you publish in an app store.