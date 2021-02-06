## Table of Contents ##

### Creating a MySQL Instance ###
`docker run --name test -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 -d mysql:8.0`

### Open bash for docker instance ###
`docker exec -it test bash`
