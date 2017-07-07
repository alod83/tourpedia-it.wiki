# Update

The `update` folder contains all the code to perform data maintenance and updating. The folder contains the following files:

* `config.ini`: provides a mapping of all sources about accommodations and attractions, defining the italian region of belonging, the Url of the source, its format and the fields from which extract informations.

* `update_accommodations.php`: initializes the accommodations' database and performs regular updating. It should be scheduled through a CronJob. It parses the ini file and calls the `CSV` function to update sources in CSV format, or specifics functions for sources in others formats.

* `update_attractions.php`: initializes the attractions' database and performs regular updating. It should be scheduled through a CronJob. It parses the ini file and calls the CSV function to update sources in CSV format, or specifics functions for sources in others formats.

* `utilities` folder: contains the `functions.php` and the `mongo.php` files. The first file defines the `CSV` function to update sources in CSV format. The `mongo.php`communicates with the database to the update of the LOG collections and the research of latitude and longitude in the old database where they are not specified.

* `sources` folder: contains the `accommodation` and the `attraction` folders. The first defines specific functions to update accommodations' sources in other format than CSV. The second folder defines specific functions to update attractions' sources in other format than CSV.
 
* `enrichment` folder: contains the `geocoding.php` file that performs geocoding for records where `latitude` and `longitude` are not available in the old database. It should be run many times at day till to reach API limit of 2500 calls per day.

It uses phpExcelReader and SimpleHtmlDom libraries. 

It also uses Google Maps Geocoding API, so it's necessary an API key that can be recovered on the Google API website (https://developers.google.com/maps/documentation/geocoding/intro). 

PHP and MongoDB are required to run these softwares.