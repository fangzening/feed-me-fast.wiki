## Overview
We planned to develop this mobile app which is for small business product's order and delivery. The users will include business owners, customers and riders. Hopefully it can be deployed through amazon AWS server and published on IOS app store and Google play. 

## Technology Stack
Right now we are trying to use React.js for our front end page design, as for our back end, we plan to build on top of Django(python) or Spring boot(java) structure. The database will be MySQL/Postgres SQL. Another solution we think of is using uni + vue + laravel to make the uni-app, then we can transfer it to a mobile app with packaging technology.


## Languages
Java/JavaScript/SQL/(python optional)


## Tools
Communication: WeChat,zoom
Coding: IntelliJ, VScode, github.

## Solution Design
High-level Context view
## sample view:
### Context diagram
![context diagram](https://user-images.githubusercontent.com/43937850/192622680-60634d9c-6a8e-47d0-a075-250afb83dc7e.png)

### container diagram
![Container diagram](https://user-images.githubusercontent.com/43937850/192622772-a90d7ee9-22a5-4abd-b32d-9f9ac4050898.jpeg)

### component diagram
![Component diagram](https://user-images.githubusercontent.com/43937850/192622986-0a62bf2a-ba34-424b-9530-4bf8e69d7b36.jpeg)

### class diagram
![Class diagram code](https://user-images.githubusercontent.com/43937850/192623032-37b9f774-8feb-47b9-a568-a4f00491ac3b.jpeg)


## Non-functional requirements
- Accessibility: planned publishment on IOS app store and google play, however, if the android environment is too complicated, probably only on IOS, based on the limited time period.
- Capacity: initial estimation about 20 orders at the same time.
- Availability: The app will cover about 20 to 30 blocks of city areas. 
- Testability: Will include unit test and manual test at the end of the development phase.
- Security: Will have encryption to protect user's account.

## Assumptions:
We are still struggling about using which kind of framework, Django/Spring boot, due to their unique characters and advantages. 