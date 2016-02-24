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
    <script data-main="js/main" src="../bower_components/requirejs/require.js">
    </script>

  </body>
</html>
````

#### main

Goto ```src/js``` and create the main file ```main.js```

````
equire.config({
  baseUrl: 'js',
  paths: {
    jquery: ['https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min', '../../bower_components/jquery/dist/jquery.min'],
    jquery_ui: ['https://ajax.googleapis.com/ajax/libs/jqueryui/1.11.2/jquery-ui.min', '../../bower_components/jquery-ui/jquery-ui.min']
  },
  // use packages to be able to use relative path in the package
  packages: [
  // bower packages
  {
    name: 'rendererjsPackage',
    location: '../../bower_components/rendererjs/src',
    main: 'js/rendererjs'
  },
  {
    name: 'viewerjsPackage',
    location: '../../bower_components/viewerjs/src',
    main: 'js/viewerjs'
  },
  {
    name: 'thbarjsPackage',
    location: '../../bower_components/thbarjs/src',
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

   // Image file object
    var imgFileObj = {
      baseUrl: 'volumes/nii/',
      imgType: 'vol',
      files: [{url: 'mri_testdata/volumes/nii/s34654_df.nii', name: 's34654_df.nii', remote: true}],
      json: {'url': 'mri_testdata/json/s34654_df.json', name: 's34654_df.json', 'remote': true}
    };

    // renderer options object
    var options = {
      container: 'renderercontainer',
      rendererId: 'xtkrenderercont',
      orientation: 'Z'
    };

    var  r = new rendererjs.Renderer(options);

    r.init(imgFileObj, function() {
          console.log('rendered!');
        });

});
````

## Download dependencies

In the root, run

```
bower install
```


#### Using XTK directly in this repo

If we want to use a custom lib that is not installed through bower (eg. XTK) in the current repo then we just add it to the ```src/js/lib``` directory.



