This page explains what you must do to set up a local installation of Lexonomy in your own computer or server.

# Getting started

Lexonomy is written in [Node.js](https://nodejs.org/en/), which means it runs on both Linux and Windows and you don't need to compile anything. You need to download and install Node.js first. Then download all the source code from this repository, put it in a directory on your computer, and navigate to that directory in your terminal. Then start Lexonomy with this:

    node lexonomy.js

This starts an instance if Lexonomy at the address `http://localhost/`. You should be able to navigate to this address with your web browser and see Lexonomy's home page. You will not be able to log in or do anything  yet, we will get that later.

**Note 1:** When launched this way, Lexonomy runs on port 80. To allow this, on some Linuxes you should type `sudo node lexonomy.js` instead of `node lexonomy.js`.

**Note 2:** Lexonomy uses [SQLite](http://sqlite.org/) for its back-end database. If you see weird errors when starting Lexonomy for the first time, this could be because the SQLite library included in Lexonomy is not compatible with your operating system. To fix that, delete the directory `node_modules/sqlite3/` and then re-install the SQLite library by typing this into your terminal: `npm install sqlite3`.

