### Consumable data
`ScrapeSnapshot`
* created_at/update_at (datetime)
* snapshot_at (datetime)
* consume_started_at (datetime)
* consume_finished_at (datetime)
* college (varchar)
* courses (json) - json array of every course provided in scrape dump

### Real-time class data
`CourseRealTime`
* created_at/update_at (datetime)
* snapshot_at (datetime)
* college (varchar)
* capacity_data (json) - json map of every course -> capacity data

### Class data
`Course`
* created_at/updated_at (datetime)
* snapshot_at (datetime)
* college (varchar)
* department (varchar)
* course_id (varchar)
* data (json)
* capacity_data (json) - most recent capacity data

### Watch & notify
`Watch`
* created_at/updated_at (datetime)
* user_id (id)
* course_id (varchar)
* attribute (varchar)