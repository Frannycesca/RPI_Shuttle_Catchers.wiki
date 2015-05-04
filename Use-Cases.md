# FindNextShuttle/ScheduleShuttle
## Identifier:
SC-UC1
## Description:
The FindNextShuttle/ScheduleShuttle use case models a user finding the next available shuttle arrival time at the location of their choosing or choosing to set text message alerts for a shuttle at a location and time of their choosing.
## Actors:
RPI Student
## Preconditions:
None
## Flow of Events:
1. User selects a route, a walking speed, and a pick up location

2. The pick up time option appears after the user selects a location

3. If the user selects the Find Next Shuttle option from the pick up time drop down menu:

4. The user clicks set shuttle alert

5. If the shuttles are still running at the current time:

6. The app notifies the user of when the next shuttle will arrive and in how many minutes it will arrive at the chosen stop

7. Else
            The app notifies the user that the shuttles are not running

8. Else If The student selects a time from the pickup time drop down menu

9. The alerts option appears to the user if they have not selected the Find Next Shuttle Option from the pickup time dropdown. 
10. The user chooses alert times (5 minutes out, 10 minutes out, and 15 minutes out)
11. The user clicks set shuttle alert
12. If the shuttles are still running at the current time:
13. Site asks user for phone number

14. Site saves phone number, alert times, and time of bus arrival; creates alert times, send text at alert times
15. The app notifies the user at each alert time with the time of arrival for the shuttle. 
16. Else
The app notifies the user that the shuttles are not running


## Postconditions:
After user leaves pages chosen options disappear


# Login/Logout
## Identifier:
SC-UC2
## Description:
The Login/Logout use case models an RPI Student logging in and logging out of their RPI account using their RCS ID
## Actors:
RPI Student
## Preconditions:
Login requires the user to be logged out when the app is opened
Login require the student to be an RPI student with a student account
Logout requires the user to be logged in when the app is opened
## Flow of Events:
### Login
The student types in their email and password
The student selects the login button
The system logs the student in using their RPI ID
### Logout
The student selects the logout button
The system logs the student out of their account

## Postconditions:
### Login
The student is navigated to the main menu of the app
### Logout
The student is navigated to the login page of the app

# AddPhoneNumber
## Identifier:
SC-UC3
## Description:
The AddPhoneNumber use case models an RPI Student adding their phone number for the Shuttle Catchers app alert system
## Actors:
RPI Student
## Preconditions:
The student has logged in and does not have a registered phone number
## Flow of Events:
The shows a button add phone number with a text box next to it
The student enters the phone number
The student clicks the add phone number button 

## Postconditions:
The app shows the phone number at the top of the page next to the user’s login information.



# SaveScheduleEntry 
## Identifier:
SC-UC4
## Description:
The SaveScheduleEntry use case models an RPI Student saving pickup locations, pickup times, and dropoff locations for either a single day or an entire week
## Actors:
RPI Student
## Preconditions:
User is logged in
## Flow of Events:

Student selects Create Schedule option.
User selects a shuttle route, a walking speed, and a pick up location
The pick up time option appears after the user selects a location
The student selects a time from the pickup time drop down menu
The alerts option appears to the user if they have not selected the Find Next Shuttle Option from the pickup time dropdown. 
The user chooses alert times (5 minutes out, 10 minutes out, and 15 minutes out)
The user clicks set shuttle alert
The student repeats previous steps for different times and/or days 


## Postconditions:
Schedule Shows the new entry on the schedule as pickup time @ location

# DeleteScheduleEntry
## Identifier:
SC-UC5
## Description:
The DeleteScheduleEntry use case models an RPI Student deleting either an individual pickup time from the schedule, or the entire schedule
## Actors:
RPI Student
## Preconditions:
Student has is logged in and has created schedule entries
## Flow of Events:
### Delete Schedule
Student clicks Delete Schedule button
System deletes all pickup times from the schedule and shows an empty schedule
### Delete Schedule Entry
User hovers over an entry with their cursor and sees a x button next to the entry
The user clicks the x
That entry is deleted from the schedule showing an empty space

## Postconditions:
The schedule shows an empty space where pickup times have been deleted from the schedule.
