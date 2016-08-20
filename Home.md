#Welcome to the naijaskillhub wiki!

##About

##Getting Started With Development
###Download Project
To begin working on the API first download the project

``git clone https://github.com/sibenye/naijaskillhub-api.git``

Then cd into the project folder and then run composer install

    $ cd naijaskillhub-api
    $ composer install

###Setup Database
I am assuming you have MySql database tool installed, like dbVisualizer or MySql Workbench. To create the database copy the sql script in this file``database_scripts/database_creation.sql`` and run it in your database tool.

###Create Tables
The table scripts are found in this folder ``database_scripts/tables/``. One at a time copy the sql scripts from each table file and run in your database tool. Copy from the files in this order;

1 access_table.sql



##API Security
NaijaSkillHub API uses api-keys to give access. An api-key can be mapped to one or more ip addresses. Also security can further be enforced by giving an api-key access to one or more controller methods.

The api-key is passed as a custom header. The custom header name is "NSH-API-KEY".