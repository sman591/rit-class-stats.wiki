### Real-time class data
`CourseRealTime`
* created_at/update_at (datetime)
* snapshot_at (datetime)
* college (varchar)
* department (varchar)
* course_id (varchar)
* data (json)

### Class data
`Course`
* created_at/updated_at (datetime)
* snapshot_at (datetime)
* college (varchar)
* department (varchar)
* course_id (varchar)
* data (json)

### Watch & notify
`Watch`
* created_at/updated_at (datetime)
* user_id (id)
* course_id (varchar)
* attribute (varchar)