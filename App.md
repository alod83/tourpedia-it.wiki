The `app` folder contains all the files for the [web application](http://tour-pedia.org/it/app/).

The web application allows the user to search for Italian accommodations in the accommodations' database. Once searched they are shown on a Google Map and, clicking on the marker, the user will be able to read all the info about that structure.

The web application uses GoogleMaps API, so is requested a key that can be recovered from the [Google Maps APIs](https://developers.google.com/maps/).

It gets datas from the accommodations' dataset, so it's necessary to first create it using the update_accommodations.php file in the update folder.

It uses jQuery libraries. Php and MongoDB are necessary to run it.