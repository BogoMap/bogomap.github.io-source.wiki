This wiki explains how to customize this repository for your own transit map.

# Environment / Architecture

The transit map online uses two repositories to work, one for the sources and one for the generated web pages.

## Generated web pages repository

The transit map relies on GitHub pages to publish the WebPage.
It is only necessary to have a gh-page branch in a repository or a repository for a user or organization in GitHub.
This repository only stores the content that will be shown to the user.

The webpage could be configured to direct to your own domain.

This repository should be "pushed" each time a modifications wants to be published.
This does not work as Jekyll, which automatically modifies the content and that is what is published.

## Source web page repository

This repository contains the sources of the web page.
The content is created with Pelican and a them based on Flex called Mombacho.
The idea of this structure is from Felix Delattre, from OSM Nicaragua / Mapanica.

The repository is auto published to the other repository each time a modification to this repository is done.
The generation of the web page is done via Travis-CI (.travis.yml file) which explains every single step should be done in order to generate the page.

# Customizing the content

The current repository is configured for the BogoMap project, which is based on the Mapanica project.
The following elements could be modified in order to personalize your own transit map.

## Root directory

Files to modify in the root directory.

* .travis.yml
  * You need to configure the key to publish in the other repository. env > global > secure. For this, you need to checkout the repository in your machine, delete this line and regenerate the key. Once the key is in this file, Travis-CI could make git push in the other repository.
* contact.html
  * This as many other html files should be modified in the headers, looking for standard tags that describe the site.
* deploy.sh
  * This script should be modified mainly in the remote repository (the web page). The other elements are the mail, the name.
* executeQuickStart
  * This scripts execute Pelican's quickstart and put the values of the repository. You can change this with the description of your transit map, the team, the language, the URL site and the time zone.
* pelicanconfOriginal.py
  * This script is from Pelican, and many elements are self explanatories to be modified. For example: Author, Sitename, Site URL, Time zone, Site subtitle, Social, Site logo, Site description, OG locale.

## Content directory

This directory is for Pelican's content.

* contact.rst
  * This file describes the contact page for this website (TODO)
* images/favicon.ico
  * Little icon the browser. Change it with your own logo.
* images/bogomap-rutas.png
  * Logo of your project. Change the name (also in the other files) and the content with your own data.
* php/submit.php
  * Report form that you can customize with your own content.

## Extra directory

This directory is copied completely at the end of Pelican's generation.
This is useful to put content that does not need to be parsed by Pelican.

* CNAME
  * File for GitHub to point the GitHub page. If you do not use GitHub pages you do not need this file.
* data/
  * This directory contains all GeoJSON files that shows the routes of your transit system. This files can be extracted from OpenStreetMap.

## Themes

This directory contains the themes for Pelican. The published theme is called Mombacho, but this is created from Flex.

* index.html
  * You need to change this file with the routes of your transit system.
* style.less
  * If you want to change the colors of the routes.
* mombacho/templates/partial/header*.html
  * Name of the project in this file.
* mombacho/templates/partial/piwik.html
  * You can put your own Piwik configuration, in order to have stats of the visitors.
* mombacho/static/css/embedd.css
  * Name of the CSS elements. If you change that, you need to change the files where the CSS elements are used.
* mombacho/static/js/public-transport.js
  * You just need to change the center of the map and the zoom for your own map (Initialize map).

In general terms, you should verify the generated site, and change the content to English or your own language.
# Local test

You can test how your web page is currently now, without exporting it to the public repository.
There are two scripts available for this: install and server.

## Install

This script will create everything: execute Pelican's quickStart, install flex as theme, download the extra libraries to create Mombacho from Flex, generate the webpage, and runs the Python's webserver in localhost:8000

## Server

This is handy when you modifies files from the already create Mombacho, and you want to check if that works as planified. It only runs Pelican to generate the pages, and then executes the Python's webserver.

