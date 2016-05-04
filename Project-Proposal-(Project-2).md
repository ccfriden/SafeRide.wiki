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
Use Case #2:
```

```

## Other Requirements
**iOS App:** 

**Web App:** 

## Value
**iOS App:** 

**Web App:** 

## Design Concept
**iOS App:** 

**Web App:** 




***
<https://www.cs.uoregon.edu/Classes/16S/cis422/docs/proposal.php>