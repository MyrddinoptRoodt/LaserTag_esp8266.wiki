# Database
To enable functionalty we used a mysql database.

![an Image explaining the data base schema](https://github.com/MyrddinoptRoodt/LaserTag_esp8266/blob/main/schemas%20and%20photos/Database_schema.png?raw=true)

we used the schema seen above. *I sincerly appolage for the non standard way of drawing it.*

As you can see the database is kept to retain the data during the game, afterwards all tables except for the team (and idealy a non connected Esp data base), that way the data base could be regenerated during a new game with no possebilety of old data being mixed in. As is obvious, this part of the project was only in its conception when our time ran out.

# Interaction schema
To enable the usage of the database we made a schema that explains all data exchange on the server and to the gun.

![This picture shows how diferent parts of the poject comunicate with each other](https://github.com/MyrddinoptRoodt/LaserTag_esp8266/blob/main/schemas%20and%20photos/program_schema.png?raw=true)

We have four major components: The dashboard, phpmyadmin (sql database), python program and the esp (laser gun).

The connection the dashboard and the sql database is done through php, this in both directions. The php files can be found in the server zip and are used for communication between sql and dashboard and vice versa. 

The parts sql, python and dashboard belong to a whole and are on the server (in this case a raspberry pi 4b).
The connection between sql and python is done via python, this in both directions. The python file is loczted in the same directory as the zip folder.

The connection between python and the esp (lasergun) is made via python and c++. C++ is done on the esp and python is done on the server, we use a self-hosted instance of mosquitto (mqtt) on the server to get data to the server (this is in both directions).

