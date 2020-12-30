# Installing jsdom
* This project generates an error: Error: jQuery requires a window with a document
* npm install jsdom 
* Change the jquery definition to: const $ = require('jquery')(new jsdom.JSDOM().window);

