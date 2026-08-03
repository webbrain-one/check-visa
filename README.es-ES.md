

# check-visa [![Build Status][travis-image]][travis-url]

  > Consulta de estado de visa nacional alemana para la Embajada de Alemania en Moscú

## Instalación

```sh
npm install --save check-visa
```

## Uso

```js
var check = require('check-visa');

const personalBarcode = '1234567';
check(personalBarcode).then(console.log); // { pdfLink: ..., result: true }
```

## Licencia

MIT © [Alexander Gudulin](http://gudulin.com)

[travis-url]: https://travis-ci.org/agudulin/check-visa
[travis-image]: https://travis-ci.org/agudulin/check-visa.svg?branch=master
