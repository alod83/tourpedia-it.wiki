The `app` folder contains all the file for the web application.

It let the user search for the structures in the global database. Once searched they are shown on a Google Map and, clicking on the marker, the user will be able to read all the info about that structure.

It uses GoogleMaps API, so is requested a key that can be recovered at the API website (https://developers.google.com/maps/).

It gets datas from the global dataset, so it's necessary to first create it using the initialize.php file in the update folder.

It uses jQuery libraries. Php and MongoDB are necessary to run it.