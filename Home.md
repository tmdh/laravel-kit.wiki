# Welcome to the Laravel Kit wiki!

![Laravel Kit logo](https://github.com/tarequemdhanif/laravel-kit/raw/master/build/icons/png/128x128.png)

## What is Laravel Kit?

[Laravel](https://laravel.com) is now one of the best PHP framework. When beginners start learning Laravel, they may get using artisan commands a quite bit harder. But what about an application which does this work without using any terminal or ```bash``` like stuffs? within a nice UI? Laravel Kit does exactly the same thing.

![Laravel Kit GIF](https://github.com/tarequemdhanif/laravel-kit/raw/master/lk.gif)

## Creating a Laravel application

Creating a Laravel application is super easy.

### Steps

1. Go to Project > New Project.
2. Create a new folder, select the new folder and click Create.

This will create a fresh Laravel 5.5 application.

## Opening an existing Laravel application

You can also open an existing Laravel project.

### Steps

1. Go to Project > Open Project.
2. Select an existing Laravel application folder and click Open.

**N.B: The project will be opened if `php artisan -V` passes.**

## Executing an artisan command

You can execute 61 artisan commands with Laravel Kit. There are 6 artisan command sections in Laravel Kit - **Auth**, **Migrate**, **Make**, **Route**, **Queue**, **More**.

| Section | Artisan commands                         |
| ------- | ---------------------------------------- |
| Auth    | `make:auth`, `auth:clear-resets`         |
| Migrate | `migrate`, `migrate:fresh`, `migrate:install`, `migrate:refresh`, `migrate:rollback` |
| Make    | `make:auth`, `make:command`, `make:controller`, `make:event`, `make:factory`, `make:job`, `make:listener`, `make:mail`, `make:middleware`, `make:migration`, `make:model`, `make:motification`, `make:policy`, `make:provider`, `make:request`, `make:resource`, `make:seeder`, `make:test` |
| Route   | `route:cache`, `route:clear`             |
| Queue   | `queue:failed-table`, `queue:flush`, `queue:restart`, `queue:table`, `queue:forget`, `queue:listen`, `queue:retry`, `queue:work` |
| More    | `clear-compiled`, `env`, `inspire`, `up`, `config:cache`, `config:clear`, `cache:table`, `event:generate`, `notifications:table`, `package:discover`, `schedule:run`, `session:table`, `storage:link`, `view:clear`, `down`, `optimize`, `preset`, `app:name`, `cache:clear`, `cache:forget`, `db:seed`, `key:generate`, `vendor:publish` |

## Console

If you want see the full output of a command execution, then go to **Console** section.

## Package Store

Install your favorite Laravel packages with Package Store. Search for packages by typing in the search bar. [See more](https://raw.githubusercontent.com/tarequemdhanif/laravel-kit/master/STORE.md)

## Top bar

There are 3 buttons in the top bar of Laravel Kit: **Serve**, **Show in Explorer**, **Open in Editor**.

### Serve

Click **Serve** button to serve. Then click **Stop serving** button to stop serving application.

### Show in Explorer

Click **Show in Explorer** button to show the project directory in Finder (for macOS) or Explorer (for Windows).

### Open in Editor

By clicking **Open in Editor**, you can open your project with your favorite text editor. You must specify *Open in Editor* command in *Settings*. These are the commands for several text editors:

- Sublime Text 3 - `subl .` [macOS](https://gist.github.com/adrianorsouza/df4759b0583dcd112da4) | [Windows](https://stackoverflow.com/questions/39691547/sublime-text-3-subl-command-not-working-in-windows-10#answer-39713501)
- Visual Studio Code - `code .` [macOS](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line) | [Windows](https://code.visualstudio.com/docs/setup/windows#_installation)