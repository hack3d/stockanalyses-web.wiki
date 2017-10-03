The repository "stockanalyses-web" is the frontend and RESTful API for the trading bot system.

## Dependencies
* PHP 7.0
* PHP 7.0 MBSTRING
* PHP 7.0 - bcmath
* Apache or Nginx as webserver
* MySQL (standalone or as a cluster) to store all data.
* RabbitMQ-Server (standalone or as a cluster) as a message queue.

## API Authentication
On the terminal: `htpasswd -nb <username> <password>`.

The result paste in the file `.htpasswd`.