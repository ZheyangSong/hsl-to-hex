# hsl-to-hex

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

Convert HSL colors to RGB colors in hex format.

## Install

```sh
npm install --save @douismyheart/hsl-to-hex
```

## API

```
require('hsl-to-hex') => Function
hsl(hue, saturation, luminosity) => String
```

## Example

```js
var hsl = require("hsl-to-hex");
var hue = 133;
var saturation = 40;
var luminosity = 60;
var hex = hsl(hue, saturation, luminosity);
console.log(hex); // #70c282
```

## License

ISC
