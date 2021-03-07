# Extras

Initially called Settings, this screen has recently been reworked to improve its usage. You can access it by clicking on ![Extras button](images/icons/settings.png "Extras button")

![Extras screen](images/extras/extras.png "Extras screen")

On it, you will some extras tools from:

- [Extras](#extras)
  - [Credits Page](#credits-page)
  - [Changelog Page](#changelog-page)
  - [Discord](#discord)
  - [Wiki](#wiki)
  - [Export For Page](#export-for-page)
  - [Settings](#settings)
    - [Theme](#theme)
    - [Cache](#cache)
    - [Backup](#backup)

## Credits Page

Check it out yourself :wink:

## Changelog Page

You can find the list of all the feature/bugs we implement/fixed on it. We retrieve it directly from <https://github.com/Nagarian/optc-box-manager/releases>

## Discord

In order to simplify communication between users and developers we have opened a Discord Server, you can join us on it to discuss about OPTC-BM. Here you can ask for help if you don't understand how to use the application or if you have some suggestions or even if you find a bug!

## Wiki

You are already on it!

## Export For Page

On this screen, you will be able to export your current box to a format compatible with other website like [Nakama Network](https://www.nakama.network/) and [OPTC-DB](https://optc-db.github.io/characters/)

![Export For Screen](images/extras/export-for.jpg "Export For Screen")

## Settings

On this screen, you will find very specific options related to OPTC-BM. Here you will be able to perform tasks like **Choose your theme**, **Clear the application cache** or **Backup your box, application settings,...**

![Settings Screen](images/extras/settings.png "Settings Screen")

### Theme

Like any other website theses days, We have implemented Dark/Light theme in order to protect your eyes from blue light. So feel free to choose which one you prefer.

### Cache

With update 2.0, we have introduced a major bug with the caching of character images. This bug lead OPTC-BM to use much more disk than required, and blocked us to push the fix automatically. If you are affected, please follow [the procedure described here](bugfix-cache-issue.md)

In case we screwed up again, we have added this specific button to perform this task more easily and directly from the application.

### Backup

This setting will allow you to control the state of your application. You will be able to perform specific and feature-oriented backup. So you will be able to :

- create backup with `Export` button ([see the official video](https://www.youtube.com/watch?v=N9NX-BYk5bI&t=264s))
- restore a previously created backup with `Import` button ([see the official video](https://www.youtube.com/watch?v=N9NX-BYk5bI&t=276s))
- reset to default, with `Reset` button ([see the official video](https://www.youtube.com/watch?v=N9NX-BYk5bI&t=290s))

And you will be able to perform backups for :

- **Character box**: this backup will contain your current box with all your characters, their levels, their limit breaks, ...
- **Sugo Cleaner**: this backup will contain all the characters you've saved in Sugp Cleaner tool (including your classification)
- **Application Settings**: This backup will contain all other settings which include: theme mode, Saved Searches and Gather Island

> It's recommended to make backup frequently, since the application runs on your browser, we cannot guarantee that he will not screw everything up.
