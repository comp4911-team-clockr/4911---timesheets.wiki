# **Online Automated Project Management System**

## The Team
* **Project Manager**
    * Don Li
* **Business Analyst**
    * Andrew Li
* **Technical Writer**
    * Anthony Kwok Chu Ng
* **Database Administrator**
    * Jackee Ma
* **UI Specialist**
    * Wesley Sura
* **QA/Testing**
    * Tony Lee
    * Joshua Cullen
    * Roscef Ramos
* **Software Development**
    * Andrew Kim
    * Carlo Conti
* **System Administrator**
    * Mary Grace Fojas

## What is Online Automated Project Management System
It is a web system will allow users to log on through their browser and record their working hours on timesheets setup by management. These recorded hours are then used to automatically generate billable hours based on employee pay rates. Additionally, the system will be able to generate estimated costs based on user-generated status reports.

## User Environment
Employees that are registered into this system by the system administrator will be able to use this program from any computer that has a web browser in the company. They will have to enter their credentials to login into the system, then have the option to access limited features of the system according to the system administrator's predefined access level.

_*look at the features section to see what are each user-level's limitation_

## Features
**Levels of Users**

There are several classes of users in the system:
* Employee
* Project Manager
* Line Manager(Supervisor)
* Assistant to Project Manager
* Human Resource
* Responsibility Engineer
* System Administrator

_*note that a user can be defined with different levels at the same time, since it corresponds to the different users he/her might be interacting with for that session._

**Global Features for all types Users**
* Login and logout of the system with their own credentials
* Check their own or other's vacation and sick leave records (depending on their the user's )
* Calculate overtime fees for salary based employees
* Calculate pay grade for each employee (??)

**Administrator only Features**
* Add new users
* Edit existing users
* Delete existing users
* View all existing users in the system with their credentials
* Backup and restore existing database
* Add new report to the system
* Edit existing report in the system
* Delete existing report in the system

**Non-administrator Features**
* Retrieve password which they have forgotten
* The help feature which shows the functions that are available on the current page

**Administrative Managerial Features**

These features are only available to the Human Resource department and the System Administrator
* Add a new employee to the system
* Delete an existing employee from the system
* Edit the information of an existing employee from the system
* Search and view the existing employees in the system
* Assigning employees for Line Managers(Supervisor) to use

**Middle-level Managerial Features**

These features are only available to Line Managers(Supervisor) and System Administrator 
* Approving timesheet that were created
* Returning timesheet for correction (??)

**Project specific Managerial Features(First-level)**

There are two levels of project specific managerial features.

These feature are only available to Project Manager and the System Administrator:
* Creating a new project in the system
* Editing an existing project in the system
* Search or view an existing project in the system
* Delete an existing project in the system
* Creating a new work package in the system
* Editing an existing work package in the system
* Search or view an existing work package in the system

These features are only available to Project Manager, Assistant to Project Manager and System Administrator:
* Entering project planning information
* Check budget for a project
* Assigning employees for a project
* Assigning employees for a work package
* Weekly report of the hours charged in each work package for the current week, month and project to date.
* Monthly report of the planned and actual work hours of each work package on the project
* Generate report of current earned value
* Generate comparison report of the actual and planned effort of each work package
* Generate cost report of the hours charged to each work package in the project for the current week

**Basic Features**

These features are available for Employees, Project Managers, Responsible Engineers and System Administrator:
* Creating a new timesheet into the system
* Editing an existing timesheet in the system
* Search or view an existing timesheet in the system
* Delete an existing timesheet in the system

**Digital Signature**

A digital signature is required for some of the documents since it needs to be approved by a supervisor. (Talk about how the digital signature is done)

## FAQ

