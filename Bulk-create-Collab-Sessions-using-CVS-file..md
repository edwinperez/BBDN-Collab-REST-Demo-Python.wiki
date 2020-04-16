# User Story:

As a Blackboard Collaborate Session Administrator, would like to batch generate Blackboard Collaborate Session for each different course included in a predefined CSV file. It should also enroll faculty members as moderators and student as participants.

## High Level requirements:
* A shell scrip to accept a required flag for the location of the files: 
> `command -d /path/to/my/files/`
* shell script should accept optional flags to identify what file should be process.
> `command -d /path/to/my/files/ -c -s -e`
* Session's setting configuration should be externalize in a file for easy configuration.
* API connection setting should be externalize for easy configuration.
* Email template should be externalize for easy configuration.
* CSV Format should have headers: 

> course.csv
```
COURSEID | COURSENAME | TEACHERID | TEACHERNAME | TEACHEREMAIL'
```

> student.csv
```
STUDENTID | STUDENTNAME | STUDENTEMAIL`
```

> enrollment.csv
```
COURSEID|STUDENTID
```

* it should iterate course.csv and create a session for each course found using settings included in settings file, enroll teachers as moderators and students as participants (relationship will be found in uploaded files).
* it should send an email to teacher and student using email addresses included in student and courses files using email template file.
* It should create a session-creation.log with line items:
``` 
<TIEMSTAMP> - Session: <SESSIONID>, <CREATED | FAIL >, for course <COURSENAME>
<TIEMSTAMP> - Enrollment for Session: <SESSIONID>, User: <STUDENT | TEACHERID>, <CREATED | FAIL >, for course <COURSENAME>
<TIEMSTAMP> - Session link: <SESSIONLINK>, to User: < STUDENTEMAIL | TEACHEREMAIL >, <SENT | FAIL >, for course <COURSENAME>
```
