The `web` folder you'll find all the files for the statistic site.

In the site there are six sections:

- "Numeri": shows an Italy map. Every region is coloured based on the number of structures in the database. The darker they are, more structure are in the database. The are two more type of visualization:
       - "Strutture/Popolazione": shows the number of structures per 1000 inhabitants,
       - "Strutture/Territorio" : shows the number of structures per 10km^2,

- "Confronto": shows a bar graph that compares the number of structure in the database with the ones that are recorded  in Booking.com website,

- "Progetto": explain the project goal,

- "Fonti": a chart that shows for each region:
       - the open data link,
       - the number of structures in the database,
       - the last update date of the open data,
       - the open data license,

- "Contatti": e-mails of the developer of the project,

- "Credits": info about the developer of the site.

It gets datas from the global dataset, so it's necessary to first create it using the initialize.php file in the update folder.

It uses bootstrap and jQuery libraries. Php, MongoDB and MySQL are necessary to run it.