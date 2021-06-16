## Development Tools
For development, we are using [Laravel](https://laravel.com/), a PHP framework that enables us to work with [MySQL](https://www.mysql.com/) relational databases. In order to serve MySQL, you'll need [Composer](https://getcomposer.org/) (dependency manager), [Xampp](https://www.apachefriends.org/es/index.html) (PHP development environment), and [MyPhpAdmin](https://www.phpmyadmin.net/) (see the database tables)

## Database
The Database contains three different tables with different attributes: 
- **Links:** 
  - URL
  - shortURL
  - title
  - private boolean
  - imageURL
  - count
  - tag_id (used to retrieve the Tags according to each Link)
- **User:**
  - email
  - type
- **Tags:** 
  - link_id (used to retrieve the user that corresponds to the tags)
  - tags: @home / candidates / contests / covid / docs / drones / electronics / github / larcOpen / mechanics / presentation / programming / robocup / sideProjects / social / sponsors / vsss / youtube / workshop

## API
The API created with Laravel serves as a communication schema between the database and the client through API calls. The API calls include requests to GET | POST | DELETE | UPDATE data in each table. The responses are in JSON format. Furthermore, the Links can be retrieved one by one, or all at the same time, applying sorting and filtering in GET requests. The API documentation can be seen in the following: [Postman Documentation](https://documenter.getpostman.com/view/14301069/TzJuBJU8)

## Endpoints and Routing
The endpoints that correspond to the requests of each table are the following:
 - http://rbgs.xyz/api/links
 - http://rbgs.xyz/api/users
 - http://rbgs.xyz/api/tags