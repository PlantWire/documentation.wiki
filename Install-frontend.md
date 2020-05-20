It is recommended to install the base-station via installer. But to get a more distributed solution it is possible to install the server as a standalone service.

# Prerequisites
- A working Apache/Nginx with php 7.3 or newer installed. For more details refer to the [Laravel Documentation](https://laravel.com)
- A supported Database server installed [see Laravel Documentation](https://laravel.com)
- A working Redis install
- Node.Js 13 or greater installed.

# Step by step

- Download the pWire frontend release from its repository inside a folder on your targetmachine.
- Configure your webserver to point to `/public` inside your folder.
- Copy the `./.env.example` file to './.env' and change the values according to your setup.
- Inside the frontend folder run the `npm install && npm run build` command
- Add a cronjob `* * * * * cd /path-to-your-frontend && php artisan schedule:run >> /dev/null 2>&1`
- Install the echo server via `npm install -g laravel-echo-server`
- Inside the frontend folder run the command `php artisan redis:subscribe` (this command should run the entire time, a service is recommended, you may look at the service shipped with the installer)
- Inside the frontend folder run the command `laravel-echo-server start` (this command should run the entire time, a service is recommended, you may look at the service shipped with the installer)
- Access the ui via your ip / domain