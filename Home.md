## Introduction

Kit is an admin panel desktop app for Laravel projects. You can execute artisan commands in a graphical user interface and also tinker with your project.

## Installation

Go to [Downloads](https://github.com/tmdh/laravel-kit#download).

## How does it work?

When you open your project in Kit, Kit will retrieve all the available artisan commands. No configuration needed.

## Open a project

1. Go to **Project -> Open Project...**.
2. Select an existing Laravel application folder and click **Open**.

## Executing artisan commands

<img src="https://github.com/tmdh/laravel-kit/blob/master/screenshots/artisan-dark.jpg?raw=true" width="800">


The left sidebar contains a list of all artisan commands in your project except `queue`. Select a command and all the detailed inputs will appear. fill in your arguments and options and you will see you output in the **Terminal** section.

To reload all the artisan commands, Go to **Project -> Reload Project**.

## Show `route:list` as a table

If you execute `route:list --json`, you will be able see the routes in a table format, by checking on **Show JSON as table**.

![Show JSON as Table Screenshot](https://i.imgur.com/ivO5vTt.png)

## Serving the application

Go to **Artisan**. Click **Serve** from the top bar to serve. This will execute `php artisan serve`. Then click **Stop** to stop serving the application.

![Serve Screenshot](https://i.imgur.com/73ppl7f.png)

## Opening in code editor

By clicking **Open in Editor**, you can open your project with your favorite text editor. You must specify *Open in Editor* command in *Settings*. These are the commands for several text editors:

- Visual Studio Code - `code .` [macOS](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line) | [Windows](https://code.visualstudio.com/docs/setup/windows#_installation)
- Sublime Text 3 - `subl .` [macOS](https://gist.github.com/adrianorsouza/df4759b0583dcd112da4) | [Windows](https://stackoverflow.com/questions/39691547/sublime-text-3-subl-command-not-working-in-windows-10#answer-39713501)

## Tinker

Tinker brings an evolved way to tinker with your application. Go to **Tinker** and type your code on the left code editor powered by Monaco Editor (vscode) and click **Tinker** in the bottom of the screen or press `Ctrl+T` on your keyboard. The output will be shown in the right editor.

## What's next?

- Eloquent Database Browser
- Previewing Emails
- Docker and SSH Support

Also I have no obligation to implement new features. And I make no money out of this app. So any [donation](https://ko-fi.com/tareque) or PR is welcome.

Thanks for reading the wiki.