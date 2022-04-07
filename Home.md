## **Vehicle Tracking System Implementation Details:**
***


### **System Requirements:**
1. .Net Core 5.0
2. Azure Function .Net Core 6
3. MSSQL SERVER

***


### **Application Architecture Diagram:**

![](https://codesource.asia/VTS.jpg)


***

### **Code Implementation Structure**
* CQRS
* Mediator
* Auto Mapper
* Fluent Validation
* Identity
* JWT token
* Azure Function
* Azure Service Bus
* Entity Framework (MSSQL server for User and Vehicle information storage)
* Cosmos DB (Vehicle Location with partition key)

***

### Application Setup and Run Steps by Steps
* In my submission there is two solution. One “VehicleTrackingSystem.sln” and another “VehicleTrackingSystem.ServiceBusTriggerFunction.sln”
* VehicleTrackingSystem.sln is responsible for UserManagement and get vehicle location data and push message to store location data
* “VehicleTrackingSystem.ServiceBusTriggerFunction.sln” trigger is responsible for getting message and call goggle api to get location details and store location data for that vehicle in cosmos DB.
* Run “VehicleTrackingSystem.ServiceBusTriggerFunction.sln”. And keep it running.
* Open solution “VehicleTrackingSystem.sln”
* Set “VehicleTrackingSystem” project as default project.
* Change “ConnectionStrings:DefaultConnection” as per your MSSQL server
configuration in “appsettings.json” file.
* Open package manager console. Run command “Add-Migration Initial”
* After that run command “Update-Database”.
* If connection established “VTSApp” database will create.
* Run “VehicleTrackingSystem”. 
* It will insert “SEED DATA” to your VTSAPP database.
* 2 users created.
   1. admin@example.com / Admin123@ [with role “Administrator”]
   2. user@example.com / User123@ [with role “User”]
* Now get token from Login Api with username and password 
* Set token using swagger ui and work with different api.

***

### **API Guideline:**
**Authenticate: [Anonymous Endpoint]**
* Register – Register New User
* Login – Provide JWT token for valid authentication.

**Vehicle: [Role required at least “ApplicationUser”]**
* vehicle – Get registered vehicle of logged in user.
* vehicle/register – Register a new vehicle
* vehicle/location/{latitude}/{longitude} – This end point will call every 30 seconds to save latitude and longitude of the user vehicle. Vehicle id will be taken from logged in JWT token. It also able to save additional valid json data.
* vehicle/lastlocation – It takes input of specific date to get last location of that date. If date is not provided it will take system now date.
* vehicle/locations- To get all stored location of specific datetime range of user vehicle. Administration: [Role required “Administrator”]
* vehicle – Get registered vehicle in our system.
* {userId}/vehicles - Get registered vehicle of logged in user.
* vehicle/{id}/locations - To get all stored location of specific datetime range of a vehicle.
* vehicle/{id}/lastlocation - It takes input of specific date to get last location of that date by vehicle id. If date is not provided it will take system now date.
* vehicle/locations- To get all stored location of specific datetime range of user vehicle. 

**Administration: [Role required “Administrator”]**
* vehicle – Get registered vehicle in our system.
* {userId}/vehicles - Get registered vehicle of logged in user.
* vehicle/{id}/locations - To get all stored location of specific datetime range of a vehicle.
* vehicle/{id}/lastlocation - It takes input of specific date to get last location of that date by vehicle id. If date is not provided it will take system now date.
* UserRole Post Request – It takes username and rolename to set a role to user.
* UserRole Delete Request – It takes username and rolename to revoke a user role.
