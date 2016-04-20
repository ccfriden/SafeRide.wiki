### Week One

**Caleb Friden**
* Implemented map and confirm screens of iOS app
* Set up GitHub Wiki

**Dylan Secreast**
* Created Meteor web app
* Set up MongoDB databases for pending requests and scheduled rides queues
* Added Google map w/ 3-mile radius circle around UO
* Added support to manually add reservations to pending requests and scheduled rides queues
* Added "admin" page to allow for front-end database purging
* Added ability to schedule pending requests, transferring the document to the appropriate collection
* Finalized local testing, preparing to deploy to DigitalOcean server to begin integrating with iOS app

**Zach Jones**
* Assisted in map and confirmation screens for the iOS app
* Started looking into UI testing and unit testing
* Found/fixed some bugs with the iOS app

### Week Two

**Caleb Friden**
* Made UI improvements to Confirm and Map screens of iOS app
* Removed some fringe-case bugs from app
* Added screen for Request Sent stage of app
* Changed input selectors for relevant fields, i.e. changed ride time field to timepicker, etc.

**Dylan Secreast**
* Uploaded Meteor webapp to Meteor's Galaxy
* Pushed initial PHP test file to explore iOS to webapp interface
* Migrated Meteor webapp to DigitalOcean server
* Added socket-io-client package
* Created websocket on meteor server startup to port 443
* Added db insert server functions on server startup

**Zach Jones**
* Implemented Settings page for the iOS app
* Started working towards using Core Data for the settings page on the iOS app
* Progressed more on some unit tests for iOS app
* Fixed some fringe-case bugs from iOS app

###Week 3

**Caleb Friden**
* Switched from using POST request to server, to using SwiftDDP to send ride requests.
* Added SwiftDDP cocoa pod to project, to allow for direct access to Meteor database from iOS app.
* Implemented iOS app side of sending ride requests to server.
* Added "Use My Location" option for setting pickup location.
* Fixed a couple bugs.

**Dylan Secreast**
* Discovered that the previously used meteor deployment meteor-up (mup) did not allow for websockets
  * Migrated project from Digital Ocean back to galaxy.meteor.com which is configured for websockets
* Patched issue that prevented ride requests from iOS to be scheduled and transferred to the "Scheduled Rides" queue
* Added ability to deny pending requests which then get sent to a "Denied Requests" database/queue
* Added numbered icon notifications of pending, scheduled, and denied queue counts onto the navbar header
* Added map markers for each document's pickup address in "Scheduled Rides" database
* Added ability to delete individual scheduled request - transfers to denied database

**Zach Jones**
* Added core data functionality to the settings page which allows for users to store their default information locally on the phone for future use of the app. (Assisted by Caleb)
* 