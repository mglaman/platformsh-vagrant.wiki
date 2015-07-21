This documents the commands provided by `platform-vagrant`.

## Setup

The setup command will read your config.yml and setup your virtual machine environment. It runs `platform` to checkout the project and specified environment into the `project` folder. It will then provision the virtual machine.

If you run `setup` again, it will reprovision the virtual machine. The plan is for it to also rebuild the current project (such as if you changed working environments in config.yml)

## SQL Sync

SQL Sync will take a database dump from the Platform.sh environment and import it into your virtual machine environment.

## Login

Runs `drush uli` on the virtual machine environment and provides a one time login link

## Reboot

Reloads the virtual machine (useful if changes made to allocated CPUs, RAM)