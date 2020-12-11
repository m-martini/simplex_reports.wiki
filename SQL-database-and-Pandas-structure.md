The code creates a SQL database from the google sheet entries.

These are the field names, which become pandas columns:  

Table:  RESPONSES
* Id TEXT
* ReportingTimestamp DATETIME
* SubmittingCall TINYTEXT
* DateOfNet DATE
* FrequencyOfNet FLOAT
* TransmitPower TINYTEXT
* TransmitHeight TINYTEXT
* SubmittedLatitude FLOAT
* SubmittedLongitude FLOAT
* Comment TEXT
* ReceivedCall TINYTEXT
* ReceivedQuality TINYTEXT

Table Hams:
* Id INT
* Call TINYTEXT
* Latitude FLOAT
* Longitude FLOAT