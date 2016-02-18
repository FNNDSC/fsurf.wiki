# Welcome to the fsurf wiki!

## Create the repo / clone initial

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
  "directory": "app/bower_components"
}
````

