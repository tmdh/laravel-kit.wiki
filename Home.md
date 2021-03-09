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

If you execute `route:list --json`, you will be able see the routes in a table format, by checking on **Show JSON as table**.

To reload all the artisan commands, Go to **Project -> Reload Project**.

## Serving the application

Go to **Artisan**. Click **Serve** from the top bar to serve. This will execute `php artisan serve`. Then click **Stop** to stop serving the application.

## Opening in code editor

By clicking **Open in Editor**, you can open your project with your favorite text editor. You must specify *Open in Editor* command in *Settings*. These are the commands for several text editors:

- Sublime Text 3 - `subl .` [macOS](https://gist.github.com/adrianorsouza/df4759b0583dcd112da4) | [Windows](https://stackoverflow.com/questions/39691547/sublime-text-3-subl-command-not-working-in-windows-10#answer-39713501)
- Visual Studio Code - `code .` [macOS](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line) | [Windows](https://code.visualstudio.com/docs/setup/windows#_installation)

## Tinker

Tinker brings an evolved way to tinker with your application. Go to **Tinker** and type your code on the left code editor powered by Monaco Editor and click **Tinker** in the bottom of the screen. The output will be shown in the right editor.

## Dark Theme

Dark theme for this app is only for subscribers. Go [here](https://gum.co/laravel-kit) and become a backer. You will receive a license key in your email.

Go to **Settings** and enter the license key and click **Activate license key**. Then you can choose your preferred theme.

Do not share the license key publicly and doing so may deactivate the license.

## What's next?

- Bug fixes
- Eloquent Database Browser
- Previewing Emails
- Docker Support

Thanks for reading the wiki.