### Goals
* **Visualize real-time class capacity**
* Present history of class capacity
* Notify of changes in class attributes

### Data storage
RIT has thousands of classes across the entire university. Storing 30-second increments of data on these classes can easily become unmanageable.

A few practices will help combat this potential avalanche of data:
* Only store 30-second increments for some fixed time window - e.g. the past 24 hours
* After the fixed real-time window, roll data into larger increments - e.g. 6 or 12 hours, depending on business use case
* Real-time data will be optimized for bulk access: storing JSON in the database rather than a huge number of tables, rows, and relations

### Monitoring metrics
Several metrics are tracked to ensure things are running smoothly. These metrics should only cover key feature use cases and data sources.

* **Size of real-time backlog** - exceeding the maximum allowed by the time window (24 hours) means we aren't properly cleaning up old data, and could exceed our database size.
* **Time since last data update** - if time between updates are consistently > 60 seconds, there is a problem with data collection; the goal is to have 30 second increments
