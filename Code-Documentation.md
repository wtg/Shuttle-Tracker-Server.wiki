##  1. High-Level Overview
1. Architecture
### Architecture Pattern
1. Model
* The Model corresponds to the structure of the data stored in the database. It defines the type of data stored within the database. The model corresponds with the Controller and Database Component.
2. Controller
* Controllers act as an interface with the Model component to process all the business logic and incoming requests, manipulate data using the Model component and interact with the Views to render the final output.
3. Migrations
* Migrations are a way of versioning the database schema and managing its evolution over time. 
4. Jobs
* Jobs, refer to operations or tasks that are executed outside the main flow of a web application, usually asynchronously
* Examples - sending emails, processing files, scheduling tasks
### Technology stack
1. Swift
![image](https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/44e35a56-9040-493b-a25f-9959839fb990)
* Swift is an open-source programming language created by Apple for building apps for Apple devices, including iOS, Mac, Apple TV, and Apple Watch.
* Read more:
> https://developer.apple.com/swift/#:~:text=Swift%20is%20a%20powerful%20and,software%20that%20runs%20lightning%2Dfast.
* Documentation:
> https://www.swift.org/documentation/
![image width="635"](https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/83792938-a79d-4def-8741-d28a064715ca)
2. Vapor
* Vapor is an open source web framework written in Swift. It can be used to create RESTful APIs, web apps, and real-time applications using WebSockets. In addition to the core framework, Vapor provides an ORM, a templating language, and packages to facilitate user authentication and authorization.[4]
* Read more: 
> https://en.wikipedia.org/wiki/Vapor_(web_framework)
* Vapor Documentation: 
> https://docs.vapor.codes/

3. Fluent:
* Fluent is an ORM framework for Swift. It takes advantage of Swift's strong type system to provide an easy-to-use interface for your database. Using Fluent centers around the creation of model types which represent data structures in your database. These models are then used to perform create, read, update, and delete operations instead of writing raw queries.
* Documentation:
> https://docs.vapor.codes/fluent/overview/

### Code Organization
1. 
<img width="191" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/146465e7-354d-46c1-8d79-9a869e32fd1d">


<img width="635" alt="Screenshot 2024-04-02 at 4 41 25 PM" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/8b19c8a4-0ba0-4eeb-9557-3bcc052a6bc9">
* It is a common practice to organize code into specific folders based on functionality. This practice promotes organization and consistency making it easier it navigate through especially when the codebase is large and has multiple components. In shuttle tracker, the code is divided into controllers, jobs, migrations and models.

### Key Components
* The shuttle tracker has the following controllers:
* Analytics: 
1. Responsible for calculating the average number of users per bus at any given moment
2. userIDs returns all the the unique IDs based on the shuttle
3. BusAvg calculates the avg number of people boarded on a shuttle
* AnalyticsEntries
1. Registers routes on the index path of its provided routes builder
2. Saves the analytics of e
* AnalyticsEntry
1. Registers routes for managing individual analytics entries.
2. Returns all the entries
* AndroidRedirects
1. Registers routes for redirects to the Android app
2. Redirects user to shuttle app on the android store
* Announcement 
1. Registers routes for managing individual announcements.
2. Read() receives all the announcements by ID
3. Delete deletes the announcement based on announcementID
* Announcements
1. Structure that registers routes for managing individual announcements.
2. Returns all announcements based on the ID
3. Deletes the particular announcement based on ID
* Bus
1. A structure that registers routes for managing individual shuttle buses.
2. Returns all shuttle locations
3. Updates shuttle location
4. Updates when a shuttle is boarded and left

### Indepth Example
<img width="909" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/192ff9d0-f0c8-4a62-a4a7-3dbb9d6dcb03">
<img width="277" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/868491b5-bdc9-499c-a7c4-37ec03813cfb">
<img width="377" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/35cc4878-a09d-4e58-ba13-e97e12594137">
<img width="566" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/7e20191e-5ee8-451b-9ed9-0e20b4f65c4b">
<img width="465" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/d74bcdcb-64ae-4fac-a9e5-10e795a9a9fd">
<img width="572" alt="image" src="https://github.com/wtg/Shuttle-Tracker-Server/assets/85595599/06ab1b1f-6787-4723-a1d6-ba7753f866ee">

## API Endpoints
* Analytics:
> Endpoints:
> Parameters:
> Responses:

* AnalyticsEntries
> Endpoints:
> Parameters:
> Responses:

* AnalyticsEntry
> Endpoints:
> Parameters:
> Responses:

* AndroidRedirects
> Endpoints:
> Parameters:
> Responses:

* Announcement 
> Endpoints:
> Parameters:
> Responses:

* Announcements
> Endpoints:
> Parameters:
> Responses:

* Bus
> Endpoints:
> Parameters:
> Responses:

* Buses
> Endpoints:
> Parameters:
> Responses:

* DataFeed
> Endpoints:
> Parameters:
> Responses:

* Log
> Endpoints:
> Parameters:
> Responses:

* Logs
> Endpoints:
> Parameters:
> Responses:

* Milestone
> Endpoints:
> Parameters:
> Responses:

