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
    "thbarjs": "FNNDSC/thbarjs#master",
    "mri_testdata": "https://github.com/FNNDSC/mri_testdata.git#master"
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
mkdir src/js src/js/lib src/styles src/templates 
cd src
touch index.html
````

The index.html

````
<!DOCTYPE html >
<html>
  <head>
    <meta charset="utf-8" >
    <title>renderjs demo</title>
    <!--Include jquery ui styles -->
    <link rel="stylesheet"  href="../bower_components/jquery-ui/themes/base/jquery-ui.min.css">
    <!--Include renderer box styles -->
    <link rel="stylesheet"  href="../bower_components/rendererjs/src/styles/rendererjs.css">

    <!--Application styles -->
    <style>
      *{
        -webkit-box-sizing: border-box;
        -moz-box-sizing: border-box;
        box-sizing: border-box;
      }
      div#renderercontainer{
        background-color: #353535;
        height: 100vh;
        width: 100%;
        margin: 0;
      }
    </style>

  </head>

  <body>

    <div id="renderercontainer"></div>

    <!-- Load scripts -->
    <script data-main="main" src="../bower_components/requirejs/require.js">
    </script>

  </body>
</html>
````

#### main

Create the main file ```main.js```

````
require.config({
  baseUrl: '../',
  paths: {
    jquery: ['https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min', 'bower_components/jquery/dist/jquery.min'],
    jquery_ui: ['https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min', 'bower_components/jquery-ui/jquery-ui.min']
  },
  // use packages to be able to use relative path in the package
  packages: [

    {
      name: 'fsurf', // used for mapping...
      location: './', // relative to base url
      main: 'src/js/fsurf'
    }
  ]
});

require(['fsurf'], function(fsurf) {

  fsurf.init();
  fsurf.printBowerDependencies();
  fsurf.printLocalDependencies();

  // Image file object
  var baseUrl = '../bower_components/'

  var imgFileObj = {
    baseUrl: baseUrl,
    imgType: 'vol',
    files: [{url: baseUrl + 'mri_testdata/volumes/nii/s34654_df.nii', name: 's34654_df.nii', remote: true}],
    json: {'url': baseUrl + 'mri_testdata/json/s34654_df.json', name: 's34654_df.json', 'remote': true}
  };

  // renderer options object
  var renderOptions = {
    container: 'renderercontainer',
    rendererId: 'xtkrenderercont',
    orientation: 'Z'
  };

  fsurf.renderImgVolume(imgFileObj, renderOptions);

});
````

Goto ```src/js``` and create fsurf module with relative paths to both local and bower component dependencies

````
define(
  [
  // bower components
  '../../bower_components/rendererjs/src/js/rendererjs',
  '../../bower_components/viewerjs/src/js/viewerjs',
  '../../bower_components/thbarjs/src/js/thbarjs',

  // relative paths to local non-AMD modules
  './lib/xtk',

  ], function(renderer, viewer, thbar) {

    fsurf = {};

    fsurf.init = function() {

      window.console.log('ready to rock');
    };

    fsurf.printBowerDependencies = function() {

      window.console.log('Bower dependencies:');
      window.console.log('rendererjs', renderer);
      window.console.log('viewerjs', viewer);
      window.console.log('thbarjs', thbar);
    };

    fsurf.printLocalDependencies = function() {

      window.console.log('Local dependencies:');
      window.console.log('XTK', X);
    };

    fsurf.renderImgVolume = function(imgFileObj, rendererOptions) {

      var  r = new renderer.Renderer(rendererOptions);

      r.init(imgFileObj, function() {
            console.log('rendered!');
        });
    };

    return fsurf;
  });
````

## Download dependencies

In the root, run

```
bower install
```

## Run a server in the root and connect to http://localhost:8000/src/

```
python -m SimpleHTTPServer
```


