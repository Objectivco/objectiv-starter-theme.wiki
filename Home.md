# Objectiv Starter Theme
This is a solid starter theme for building WordPress themes on top of the [Timber Framework](http://upstatement.com/timber/). You can build your own parent theme on top of this starter or create a [child theme](https://codex.wordpress.org/Child_Themes).

## Timber Framework
If you are not familiar with the [Timber framework](http://upstatement.com/timber/), this starter theme will look very different from other WordPress themes. The main difference is that Timber separates the logic of your code from the HTML templates. [Twig](http://twig.sensiolabs.org/) is used for the templating language to access the logic in the separate PHP files.

Before developing with our starter theme, we highly recommend that you read both the Timber and Twig documentation  to get a grasp of how things work in this starter theme.

## Composer
[Composer](https://getcomposer.org/) manages our PHP dependencies manager and is used to install Timber and plugins that we will need and don't want your clients to be able to remove or update. 

## Yarn
We use [Yarn](yarnpkg.com) as our package manager instead of NPM. It's a lot faster and contains all of the packages in the NPM repository. Please read through the Yarn documentation to learn how to use it to install and manage your dependencies.

## Gulp
We handle all of our compiling and minifying with [Gulp](http://gulpjs.com). Gulp will automatically watch and compile the Sass and JS files in the `assets` directory. [Bitters](http://bitters.bourbon.io/), [Bourbon](http://bourbon.io), & [Neat](http://neat.bourbon.io/) all come bundled with the theme.

## Theme Hook Alliance
We use the [Theme Hook Alliance](https://github.com/zamoose/themehookalliance) to provide hooks for theme and plugins developers to more easily extend the theme.