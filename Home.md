# Project Roadmap
## 🗃️ Tables Needed
- [ ] Instructors (id, name, type - personal or group, class times? - can have this in the instructor-class table)
- [ ] Classes (instructor id, times, location - made up room numbers, class name/type - ex yoga, goal type - ex flexibility, ) - holds all classes
- [ ] Classes (instructor id, times, location - made up room numbers, class type, goal type) - holds all group classes
- [ ] Classes (instructor id, times, location - made up room numbers, class type, goal type) - holds all one-on-one classes - these might be redundant but if there's separate windows would it be easier to use separate tables? maybe include user id to make it more worth it?
- [ ] Admin (id - could name this the sin#?, name, email or any other method of security - an attribute to store how they're accessing the admin board)
- [ ] Schedule table for each instructor (instructor id, times, location, class type, goal type, student count)

## 🛠️ Features
- [ ] Users need to be able to input health metrics
- [ ] Dashboard needs to show user-specific data instead of dummy data
- [ ] Users need to be able to schedule, reschedule, or cancel personal training sessions
- [ ] Registering for group fitness classes need to be create a relationship to that class
- [ ] Users need to see reminders for their sessions
- [ ] Implement different dashboards for trainers and staff members
    - [ ] Trainers should be able manage their schedules, view member profiles, and input progress notes after each training session
    - [ ] Administrative staff should have features that allow them to oversee club resources effectively, like managing room bookings, monitoring fitness equipment maintenance, and updating class schedules
- [ ] Administrative staff needs a robust system to oversee billing, process payments for membership fees, personal training sessions, and other services, and monitor club activities for quality assurance
- [ ] Implement loyalty points system

## 📝 Report
### 2.1 Conceptual Design
Explain the conceptual design of the database: the ER-diagram for the Health and Fitness Club, and assumptions made regarding cardinalities and participation types. Ensure that assumptions align with the problem statement in Section 1.

### 2.2 Reduction to Relation Schemas
Reduce your ER-diagram into relation schemas and list them.

### 2.3 Normalization of Relation Schemas
Given the problem statement and your design, write functional dependencies. Show that your schemas are in a good normal form or demonstrate their decomposition into one.

### 2.4 Database Schema Diagram
Show the final schema diagram for the club. It should resemble the schema diagram of a university database, as covered in this course.

## ✅ Requirements 
- Members have a first name, last name, email, unique member ID, and password.
- Each member has a profile. A profile has the user's info such as height, weight, and health metrics which are sleep quality, strength, speed, and endurance. The metrics are scored on a scale of 1-10. The profile also keeps track of exercise routines (maybe how often they do it? Favorite from a set of routines? idk how we wanna do this one), fitness achievements (idk how to do this part too), and health stats (same as metrics).
- The platform will also enable members to schedule, reschedule, or cancel personal training sessions with certified trainers. Furthermore, members can register for group fitness classes, workshops, and other events, ensuring they always stay updated with their schedules and receive timely reminders for their sessions.
- On the other side, the system should empower trainers with tools to manage their schedules, view member profiles, and input progress notes after each training session. 
- Administrative staff, the backbone of the club’s operations, should have features that allow them to oversee club resources effectively. This includes managing room bookings, monitoring fitness equipment maintenance, and updating class schedules. 
- Additionally, they should have a robust system to oversee billing, process payments for membership fees, personal training sessions, and other services, and monitor club activities for quality assurance. 
- The club’s unique selling point is its loyalty program; every transaction earns members loyalty points, which can be redeemed for future services.