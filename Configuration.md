# **simplr-gulp Configuration v2.0.2**
`gulpconfig.json` file API.

## Directories
### Source 
> Project source directory.

* **Type**: `string` 
* **Default**: `src`

### Build 
> Project build directory.

* **Type**: `string`
* **Default**: `wwwroot`

### App
> App folder in [`Directories.Source`](#source) and [`Directories.Build`](#build) directories.

* **Type**: `string`
* **Default**: `app`

## TypescriptConfig
### Development
> Typescript compilation settings file for development.

* **Type**: `string`
* **Default**: `tsconfig.json`

### Production
> Typescript compilation settings file for production.

* **Type**: `string`
* **Default**: `tsconfig.production.json`

## BundleConfig
### AppFile
> Main app file in [`Directories.App`](#app) directory.

* **Type**: `string`
* **Default**: `app.js`

### BuildFile
> Build file in [`Directories.App`](#app) directory.

* **Type**: `string`
* **Default**: `build.js`

### Include
> Include packages in [JSPM](http://jspm.io) bundle.

* **Type**: `Array<string>`
* **Default**: `["css"]`

### Exclude
> Exclude packages from [JSPM](http://jspm.io) bundle.

* **Type**: `Array<string>`
* **Default**: `[wwwroot/js/app/**/*]`

## WebConfig
> Web config file name in [`Directories.Source`](#source) and  [`Directories.Build`](#build) directories.

* **Type**: `string?`
* **Default**: `null`


## CfgVersion
> simplr-gulp configuration file version.

* **Type**: `number`
* **Default**: `2.02`