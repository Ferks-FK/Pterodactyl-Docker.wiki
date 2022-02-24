<h2 align=center> Welcome to the official Pterodactyl-Docker script wiki!</h2>

### Information

- This wiki is dedicated to the Pterodactyl-Docker script, and to nothing else.
- Here you will learn the basic handling for your pterodactyl in docker.
- This wiki will not teach you how you can install pterodactyl with docker, because the script itself is easy to understand.

### Manage your containers

- First, go to the default folder where your `docker-compose.yml` configuration file is located, the default location is `/var/pterodactyl`.
- Once you are inside this folder, you can start using some commands to manage your containers, such as stop, delete, restart, etc.
- Main Commands:
   
   * `docker compose stop`           -> Stop all containers.
   * `docker compose start`          -> Start all containers.
   * `docker compose restart`        -> Restart all containers.
   * `docker compose down`           -> Stop and delete all containers, this does not remove anything (Database, users, etc).
   * `docker compose up --build -d`  -> Creates and starts over deleted containers with all their data (Users, Databases, etc).
   * `docker stats`                  -> Shows information about all active containers, such as CPU usage, memory, etc.
   * `docker compose --help`         -> Shows all docker compose commands.

### Important warnings

- Do not delete the `docker-compose.yml` file from the `/var/pterodactyl` directory, it is needed to manage your containers, the same goes for the directory itself.
- You can customize the file mentioned above to whatever you want, but you need to know what you are doing.
- After any changes to this file stop all containers with `docker compose down` and build them again with `docker compose up --build -d`.
- All the commands mentioned on this page are safe to use, nothing will be lost.

