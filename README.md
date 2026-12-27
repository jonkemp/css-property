# css-property [![CI](https://github.com/jonkemp/css-property/actions/workflows/main.yml/badge.svg?branch=master)](https://github.com/jonkemp/css-property/actions/workflows/main.yml)

[![NPM](https://nodei.co/npm/css-property.png?downloads=true)](https://nodei.co/npm/css-property/)

> CSS property constructor

## Install

Install with [npm](https://npmjs.org/package/css-property)

```
npm install --save css-property
```

## Usage v2

```js
var selector = require('style-selector'),
    property = require('css-property'),
    bodySelector = selector('body'),
    prop = property('font-family', 'Arial', bodySelector);

console.log(prop.prop);             // font-family
console.log(prop.value);            // Arial
console.log(prop.selector.text);    // body
console.log(prop.toString());       // font-family: Arial;
```

## Usage v1

```js
var Selector = require('style-selector'),
    Property = require('css-property'),
    bodySelector = new Selector('body'),
    prop = new Property('font-family', 'Arial', bodySelector);

console.log(prop.prop);             // font-family
console.log(prop.value);            // Arial
console.log(prop.selector.text);    // body
console.log(prop.toString());       // font-family: Arial;
```

## v2 API

### property(prop, value, selector)

#### prop

Type: `String`  
Default: `none`

Property

#### value

Type: `String`  
Default: `none`

Value

#### selector

Type: `Object`  
Default: `none`

Selector the property originates from.

### property.compare(property)

Compares with another Property based on Selector#specificity.

#### property

Type: `Object`  
Default: `none`

Property to compare.

#### property.toString()

Returns CSS property.

## v1 API

### Property(prop, value, selector)

#### prop

Type: `String`  
Default: `none`

Property

#### value

Type: `String`  
Default: `none`

Value

#### selector

Type: `Object`  
Default: `none`

Selector the property originates from.

### Property.prototype.compare(property)

Compares with another Property based on Selector#specificity.

#### property

Type: `Object`  
Default: `none`

Property to compare.

#### Property.prototype.toString()

Returns CSS property.

## Credit

The code for this module was originally taken from the [Juice](https://github.com/Automattic/juice) library.

## License

MIT

## Development

Use Node 24 and run `npm ci`, `npm run lint` and `npm test`.
For watch mode, run `node --watch test.js`. CI also runs the synchronous
assertions on Node 10 and 12 for compatibility.

The npm overrides for `test-exclude` keep c8 on patched versions of `glob`
and `minimatch`. Recheck both overrides when updating c8.

## Coverage

Use Node 24 with full Git history. Run `npm run coverage:gate` for a fresh
suite and both checks, `npm run coverage` for reports alone, or
`npm run test:coverage-gate` for policy fixtures.

The inventory covers `index.js`.
The c8 line floor is 61/68, measured using the tests from `05ea956`.
The old nyc count was 13/17. The providers count lines differently.
At least 80% of changed code lines must have hits. Blanks, comments and
lines containing only grouping delimiters, commas or semicolons are excluded
from this comparison. Zero eligible lines is N/A. Branches, statements
and functions are informational.

The Linux Node 24 job reports missed lines in the Actions summary and keeps
`gate.json`, `coverage-final.json` and `lcov.info` for seven days.
PRs compare with the merge base and pushes with the previous tip.
Clean local and manual runs use the first parent. A root commit counts all
production lines. Local edits compare with HEAD.
