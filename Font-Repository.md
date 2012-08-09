jQuery Webfonts extension provides a very flexible and extensible font repository configuration. The extension can work with any font repository residing locally with the extension or in a remote server.

## Repository structure

A font repository definition is a javascript object with the following structure
```javascript
var exampleRepo = {
    base : 'path/to/root_of_repo',
    languages : {
        en : [ 'EnglishFont1', 'EnglishFont2' ],
        hi:  [ 'HindiFont1', 'HindiFont2', ...]
    },
    fonts : {
      'EnglishFont1' :  {
              eot : 'path/to/FontName.eot',
              woff : 'path/to/FontName.woff',
              ttf : 'path/to/FontName.ttf',
              svg : 'path/to/FontName.svg',
              version : '0.01',
              variants: {
                'bold' : 'FontName Bold', // Name of the font variant. Should be defined in fonts
                'italic' : 'FontName Italic'
             }
       },
      'HindiFont1' :  {
              eot : 'path/to/FontName.eot',
              woff : 'path/to/FontName.woff',
              ttf : 'path/to/FontName.ttf',
              svg : 'path/to/FontName.svg',
              version : '0.01',
    }
}
```
