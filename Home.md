#Welcome to the naijaskillhub wiki!

##About

##Getting Started With Development
To begin working on the API first download the project

``git clone https://github.com/sibenye/naijaskillhub-api.git``

Then cd into the project folder

    cd naijaskillhub-api
    composer install

##API Security
NaijaSkillHub API uses api-keys to give access. An api-key can be mapped to one or more ip addresses. Also security can further be enforced by giving an api-key access to one or more controller methods.

The api-key is passed as a custom header. The custom header name is "NSH-API-KEY".