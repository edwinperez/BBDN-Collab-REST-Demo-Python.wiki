# User Story:

As a Blackboard Collaborate Session Administrator, would like to batch generate Blackboard Collaborate Session for each different course included in a predefined CSV file. It should also enroll faculty members as moderators and student as participants.

## High Level requirements:
* A shell scrip to accept a flag for the location of the file for each file type: 

`command -c /path/to/my/course.csv -s /path/to/my/student.csv -e /path/to/my/enrollment.csv`
* Session's setting configuration should be externalize in a file for easy configuration.
* API connection setting should be externalize for easy configuration.
* CSV Format should have headers: 

⋅⋅* course.csv
`COURSEID | COURSENAME | TEACHERNAME | TEACHEREMAIL`

⋅⋅* student.csv
`STUDENTID | STUDENTNAME | STUDENTEMAIL`

⋅⋅* enrollment.csv
`COURSEID|STUDENTID`
