# Installation

This file includes instructions on how to install the project locally.

## System Requirements

* Ubuntu 16.04 or later
* NodeJS v6.10
* Espeak
* Python v2
* MariaDB

## How to install the NodeJS app [LINUX ONLY]

### Download the project

This can be done in 2 different ways:

#### Clone Github Repo

One way to do it is by cloning the github repository locally. **git is required for this step**

```bash
git clone https://github.com/dirchev/gcunav.git
```
#### Download ZIP archive

The ZIP of the project can be downloaded from the [github relases page](https://github.com/dirchev/gcunav/releases). The archive has to be unzipped before proceeding with the next step.

### Install dependencies

First, all of the NodeJS libraries used in the project have to be installed. Each library may have specific requirements.
To do this a command has to be executed from the project root directory

```
npm install
```

## Set up MariaDB

Database has to be managed separately. The SQL file that is needed to be imported in the DB is located in the `database.sql` file.

## Set up credentials

The last step is to set up the access to the DB as well as an admin account. This is done via a `secret` folder, which has to be created in the project root. It have to contain three files:

### `endpoint.json`

This file specifies where the project is located. This is needed for the generation of QR codes within the app.
Example file

```json
{
  "endpoint": "127.0.0.1:3000"
}
```

### `mysql.json`

This file specifies the credentials, that will be used from the NodeJS application to connect to the database

Example file

```json
{
  "host": "localhost",
  "user": "mysql_user",
  "password": "password",
  "database": "gcu_nav"
}
```

### `user.htpasswd`

This file contains the BasicAuth credentials. They are used for the administration panel (located on `/admin`)

Example file (username `admin` and password `password`)

```htpasswd
admin:password
```

## Project Start

In order to run the server, a command has to be executed. It creates connections to the database and sets up an HTTP server, listening on port `3000` or port, that is specified from the environment.

```bash
node index.js
```

END OF FILE