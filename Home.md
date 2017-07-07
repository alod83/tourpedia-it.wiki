Welcome to the Tour-Pedia wiki!

This repository contains the code of [Tourpedia](http://tour-pedia.org/it), the Italian portal of tourism, based on open data.
The main goal of Tourpedia is to create an italian portal for tourism observation.
Firstly, the user is able to consult two databases constantly updated: one of all the accomodation facilities and the other about tourist attractions on the italian territory. The databases are automatically updated through a software that gets all the data from the open data released from public amministration.

The user can also consult a web portal that contains the results of a statistic study made during the development of this project. 

Tourpedia provides a first version of the web application that let the user search the accomodation facilities in a city and see where they are located on a map.

In the project there are three folders that represent the three sections:
- `web`: the files for the statistic portal,
- `update`: the software that initializes and updates the databases,
- `app`: the web application that uses the accommodations' database and shows all the structures in it.

## Prerequisites
* PHP >= 5.5
* [Mongo DB](https://www.mongodb.com)

## License
[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

## Getting the source
Get the code by forking the GitHub repository and cloning your fork, or directly clone the main repository:

`git clone git@github.com:alod83/tourpedia-it.git`

## Credits
This project was implemented by Giacomo Gregori (giacomo.gregori87@gmail.com) and Elisabetta Triolo (elisatriolo91@gmail.com) as a thesis work, under the supervision of [Andrea Marchetti](http://www.iit.cnr.it/andrea.marchetti) and [Angelica Lo Duca](http://www.iit.cnr.it/angelica.loduca).