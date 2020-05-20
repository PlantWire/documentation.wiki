# General
To configure the pwire-frontend go to the directory in which the frontend executable is stored (if installed by installer `/etc/pwire/frontend`) and have a look at the file `.env`. The file is structured as env-file. If the the file does not exist you can copy the `.env.example` file to `.env`

A empty configuration file should look like this
```
APP_NAME=pWire
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=pusher
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
REDIS_PREFIX=""

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=null
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=

PUSHER_APP_ID=122a73b2582681a4
PUSHER_APP_KEY=ab660dc1bb536afe6f20a3b4327756d3
PUSHER_APP_SECRET=null

LARAVEL_ECHO_SERVER_AUTH_HOST=localhost
LARAVEL_ECHO_SERVER_HOST=localhost
LARAVEL_ECHO_SERVER_PORT=6001
LARAVEL_ECHO_SERVER_DEBUG=false
LARAVEL_ECHO_SERVER_REDIS_HOST=localhost
LARAVEL_ECHO_SERVER_REDIS_PORT=6379
LARAVEL_ECHO_SERVER_REDIS_PASSWORD=null

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

MAX_AMOUNT_OF_MEASUREMENTS_PER_SENSOR_TO_DISPLAY=15
```

Within this file you may adjust the options to fit your needs.

# Options
Custom options specific to pwire are listet here. For laravel options see the [Laravel Documentation](https://laravel.com).

| Key                                              | Default                          | Description                                                                                 |
|--------------------------------------------------|----------------------------------|---------------------------------------------------------------------------------------------|
| PUSHER_APP_ID                                    | 122a73b2582681a4                 | The APP_ID which should be used to acces the local laravel echo server (Should be changed)  |
| PUSHER_APP_KEY                                   | ab660dc1bb536afe6f20a3b4327756d3 | The APP_KEY which should be used to acces the local laravel echo server (Should be changed) |
| PUSHER_APP_SECRET                                | null                             | The pusher app secret, should always be null                                                |
| LARAVEL_ECHO_SERVER_AUTH_HOST                    | localhost                        | Url to the local laravel installation. Should always be localhost                           |
| LARAVEL_ECHO_SERVER_HOST                         | localhost                        | THe Echo server Host. Should always be localhost                                            |
| LARAVEL_ECHO_SERVER_PORT                         | 6001                             | The echo server port. Should always be localhost                                            |
| LARAVEL_ECHO_SERVER_DEBUG                        | false                            | Enable the echo server debug mode.                                                          |
| LARAVEL_ECHO_SERVER_REDIS_HOST                   | localhost                        | Should be the same as REDIS_HOST                                                            |
| LARAVEL_ECHO_SERVER_REDIS_PORT                   | 6379                             | Should be the same as REDIS_PORT                                                            |
| LARAVEL_ECHO_SERVER_REDIS_PASSWORD               | null                             | Should be the same as REDIS_PASSWORD                                                        |
| MIX_PUSHER_APP_KEY                               | PUSHER_APP_KEY                   | Should not be changed                                                                       |
| MIX_PUSHER_APP_CLUSTER                           | PUSHER_APP_CLUSTER               | Should not be changed                                                                       |
| MAX_AMOUNT_OF_MEASUREMENTS_PER_SENSOR_TO_DISPLAY | 15                               | Max amounts of measurements to display on the dashboard view.                               |