This page explains what you must do to set up a local installation of Lexonomy on your own computer or server.

# Getting started

Lexonomy is written in [Node.js](https://nodejs.org/en/), which means it runs on both Linux and Windows and you don't need to compile anything. You need to download and install Node.js first. Then download all the source code from this repository, put it in a directory on your computer, and navigate to that directory in your terminal. Then start Lexonomy with this:

    node lexonomy.js

This starts an instance if Lexonomy at the address `http://localhost/`. You should be able to navigate to this address with your web browser and see Lexonomy's home page. You will not be able to log in or do anything  yet, we will get to that later.

**Note 1:** When launched this way, Lexonomy runs on port 80. To allow this, on some Linuxes you should type `sudo node lexonomy.js` instead of `node lexonomy.js`.

**Note 2:** Lexonomy uses [SQLite](http://sqlite.org/) for its back-end database. If you see weird errors when starting Lexonomy for the first time, this could be because the SQLite library included in Lexonomy is not compatible with your operating system. To fix that, delete the directory `node_modules/sqlite3/` and then re-install the SQLite library by typing this into your terminal: `npm install sqlite3`.

# Configuring your installation

Open the file `siteconfig.json`. This contains some configuration options for your Lexonomy installation. Let's look at those you will probably want to change at this stage.

    "baseUrl": "http://localhost",
    "rootPath": "/"

These two things, when concatenated, are the URL of your Lexonomy installation. Make sure that `baseUrl` does *not* end in a forward slash, and make sure that `rootPath` begins with a forward slash!

    "admins": ["valselob@gmail.com"]

This is an array of one or more e-mail addresses. People listed here are administrators: they can access everything in Lexonomy (including other people's dictionaries) and they can create/change/delete user accounts.

    "trackingCode": "..."

This is an HTML snippet which Lexonomy inserts into every public-facing web page. You can replace this with your own tracking code from Google Analytics, StatCounter and so on.

Once you have updated `siteconfig.json`, you need to run an initialization script to create user accounts for the administrators listed under `admins`. To do this, go to your terminal and run this:

    node init.js

The script will tell you that it has created user accounts for the administrators and what their passwords are. You can use this information to log into your local installation of Lexonomy (and perhaps change the password then).