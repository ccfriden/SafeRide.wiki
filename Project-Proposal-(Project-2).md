## Overview
For the second development cycle, we plan on expanding the current functionality of both the iOS App and Web App. More specifically, we plan on adding "driver-side" functionality within iOS to allow Safe Ride drivers to view scheduled queue information, utilize mapped GPS directions, and mark a ride as complete to update the Web App. Additional functionality will also allow for a customer (UO Student) to request rides and view a reservation status from the Web App.

## Stakeholders
Safe Ride core staff, Safe Ride employees, Safe Ride interns & volunteers, and current UO students, faculty, and staff.

## System Context
**iOS App:** 

**Web App:** The Web App is based on the [Meteor 1.3](https://www.meteor.com/) platform, a full-stack JavaScript app solution. The front-end, both customer-facing and employee-facing, utilize [Bootstrap 3](https://getbootstrap.com/) to achieve a responsive framework and employs various open source plugins. Google's JavaScript Maps API is also used to plot scheduled rides within Safe Ride's area of service for a at-a-glance view to prioritize a route. The back-end database is a remote MongoDB hosted on [mLab](https://mlab.com/) to assure data integrity with separation from core code. Finally, the Meteor application is hosted and deployed to [Galaxy](https://www.meteor.com/galaxy), a Meteor-specific cloud platform that utilizes automatic load balancing, full logging and performance metrics, SSL support, and zero downtime with coordinated version updates.

## Behavioral Requirements (Use Cases)
**iOS App:** 

Use Case #1:
```

```
Use Case #2:
```

```

**Web App:** 

Entering Reservation Request:
```
Submitting a reservation request (customer) or entering a reservation and/or scheduled ride manually (Safe Ride staff) enforces form validation to ensure both data consistency and that all required information has been entered:

Full Name: Any string longer than 3 characters.
UO ID 95#: Only allows for numbers to be entered, first digit must be 9, second digit must be 5, and limits entry to 9 digits total.
Phone Number: Only allows for numbers to be entered in the forced format of 555-555-5555. Hyphens are added automatically as user types and limits entry to 10 digits.
Pickup Location: As user begins typing in an address, a Google "places" list appears with matching addresses for the user to click and auto-complete their entry.
Dropoff Location: See pickup location.
Pickup Time: Upon clicking in the pickup time field, a [ClockPicker](https://weareoutman.github.io/clockpicker/) modal pops up allowing, and requiring, the user to intuitively select their pickup time.
# Riders: A dropdown single-item selection list to select either 1, 2, or 3 riders.

On submit/enter ride, a notification is displayed either verifying successful validation and submission, or preventing submission when failing validation with a specific error message highlighting the applicable incorrect fields. 
```
Scheduling Pending Requests
```
The Safe Ride employee-facing web app displays a queue of all pending requests made by customers from both the iOS app and the customer-facing web app. Employees have the ability to see all relevant information regarding a request then choose to either approve the request or deny. Both options are in the format of two buttons next to each request, one green and one red, respectively. Approving a request automatically moves the item into the "Scheduled Rides" queue in addition to plotting a marker on the displayed Google Map. Clicking on the marker will display the name, pickup address, and pickup time of the respective reservation. Finally, denying a request will automatically move the item into the "Denied Queue" where employees will have the opportunity to notify the customer.
```
Checking Reservation Status
```
Customers have the option to verify the current status of their reservation by clicking on the "Check Reservation Status" button on the web app's homepage. Clicking the button causes a modal to popup, prompting the user to enter their UO ID 95#. This field has similar input restrictions as described in the Entering Reservation Request use case. Upon submitting a valid id, a notification will display the status of their reservation depending on which queue it currently resides in: pending, scheduled, or denied. If the user enters a UO ID that does not exist within the database, a error message is displayed reporting to contact Safe Ride by phone.
```
## Other Requirements
**iOS App:** 

**Web App:** Viewing the Safe Ride employee-side of the web app requires an employee to login with username and password. These credentials are stored in MongoDB and verified when attempting to login. Creating a new employee profile is possible within the "Admin" section of the employee-side, accessible by any other employee that is able to already login. Customers are not able to create accounts, preventing them from accessing any data stored in MongoDB besides that as described in the Checking Reservation Status use case.

## Value
**iOS App:** 

**Web App:** Adding a customer-facing platform allows for requesters to have another avenue of access to request a ride. Doing so can often be quicker than placing a request by phone and also ensures data is accurately entered whereas information gathered over the phone may not always be consistent.

## Design Concept
**iOS App:** 

**Web App:** Please see [Imgur Album](http://imgur.com/a/3i5Pa) of design concept.




***
<https://www.cs.uoregon.edu/Classes/16S/cis422/docs/proposal.php>