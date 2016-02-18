# Welcome to the fsurf wiki!

## Create the repo / clone initial

## First time setup

### bower.json

First, in the checkout, create a bower.json

````
{
  "name": "fsurf",
  "version": "0.0.0",
  "homepage": "https://github.com/FNNDSC/fsurf",
  "authors": [
    "Rudolph <rudolph.pienaar@gmail.com>"
  ],
  "dependencies": {
    "jquery": "~2.1.3",
    "jquery-ui": "~1.11.2",
    "requirejs": "~2.1.15",
    "viewerjs": "FNNDSC/viewerjs#master",
    "rendererjs": "FNNDSC/rendererjs#master",
    "thbarjs": "FNNDSC/thbarjs#master"
  }
}
````

#### .bowerrc

In the root of the repo create a .bowerrc which specifies where the bower components will be installed into our repo (when you do ````bower install````.


````
{
  "directory": "bower_components"
}
````

#### index.html for app.

Now, create a directory "src" and create and index.html

````
mkdir src/js src/styles src/templates src/lib
cd src
touch index.html
````

The index.html

````
<!DOCTYPE html >
<html>
  <head>
    <meta charset="utf-8" >
    <title>hello world demo</title>
  </head>
  
  <body>
    HELLO FROM FSURF!
 
    <script data-main="js/main" src="../bower_components/requirejs/require.js">    
    </script>
  </body>
</html>
````

#### main

Goto ```src/js``` and create the main file ```main.js```

````
require.config({
  paths: {
    jquery: ['https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min', '../../bower_components/jquery/dist/jquery.min'],
    jquery_ui: ['https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min', '../../bower_components/jquery-ui/jquery-ui.min']
  },
  // use packages to be able to use relative path in the package
  packages: [
  // bower packages
  {
    name: 'rendererjsPackage', // used for mapping...
    location: '../../bower_components/rendererjs/src',   // relative to base url
    main: 'js/rendererjs'
  },
  {
    name: 'viewerjsPackage', // used for mapping...
    location: '../../bower_components/viewerjs/src',   // relative to base url
    main: 'js/viewerjs'
  },
  {
    name: 'thbarjsPackage', // used for mapping...
    location: '../../bower_components/thbarjs/src',   // relative to base url
    main: 'js/thbarjs'
  }
  ]
});
require([
  'rendererjsPackage',
  'viewerjsPackage',
  'thbarjsPackage',
  'jquery', 'jquery_ui'], function(renderer, viewer, thbar, $) {
  
  window.console.log('ready to rock');
  window.console.log(renderer);
  window.console.log(viewer);
  window.console.log(thbar);
});
````

