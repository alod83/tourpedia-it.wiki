# Update

The `update` folder contains all the code to perform data maintenance and updating. The folder contains the following files:

* `initialize.php`: initializes the database. It should be run just once, when the database is be created for the first time. This file populates the database, setting to NULL the fields `latitude` and `longitude` where are not available.

* `geocode.php`: performs geocoding for records where `latitude` and `longitude` are not available. It should be run many times at day till to reach API limit of 2500 calls per day.

* `update.php`: performs regular updating. It should be scheduled through a CronJob.

It uses phpExcelReader and SimpleHtmlDom libraries. 

It also uses Google Maps Geocoding API, so it's necessary an API key that can be recovered on the Google API website (https://developers.google.com/maps/documentation/geocoding/intro). 

PHP and MongoDB are required to run these softwares.