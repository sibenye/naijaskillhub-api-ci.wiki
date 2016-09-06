#Welcome to the Naijaskillhub API wiki!

##About
Naijaskillhub API is the api layer for the Naijaskillhub frontend UI.
It exposes endpoints for creating and managing Users and their portfolios.

##Getting Started With Development
###Download Project
To begin working on the API first download the project

``git clone https://github.com/sibenye/naijaskillhub-api.git``

Then cd into the project folder and then run the following commands

    cd naijaskillhub-api
    composer install
    npm install apidoc -g

###Setup Local Database
I am assuming you have MySql database tool installed, like dbVisualizer or MySql Workbench. To create the database and it's objects copy the sql scripts in this folder``db_init_scripts/`` and run it in your database tool. You would have to run them in the following order;

1. access_table.sql
2. apikeys_table.sql
3. categories_table.sql
4. credentialtypes_table.sql
5. userattributes_table.sql
6. users_table.sql
7. usersessions_table.sql
8. userstandardcredentials_table.sql
9. usergenericcredentials_table.sql
10. userattributevalues_table.sql
11. portfolios_table.sql
12. portfolios_videos_link_table.sql
13. portfolios_images_link_table.sql

###Make Sure Unit Tests Pass
While in the root folder "naijaskillhub-api", run
``./application/tests/phpunit.sh``

###Confirm Successfull installation
To confirm you've done everything right go to http://localhost/naijaskillhub-api/

##API Security
NaijaSkillHub API uses api-keys to give access. An api-key can be mapped to one or more ip addresses. Also security can further be enforced by giving an api-key access to one or more controller methods.

The api-key is passed as a custom header. The custom header name is "NSH-API-KEY". See Example below

    curl -X GET -H "NSH-API-KEY: 840f64e35842d6a7527c24ff80b" "http://localhost/naijaskillhub-api/admin/categories"

##InLine Documentation
This project uses <a href="http://apidocjs.com/">APIDOC inline documentation</a> to generate the documentation for each endpoint.

Whenever you add/modify/delete the inline documentation run ``apidoc`` before committing your changes.