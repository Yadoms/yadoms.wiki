Develop a widget is relatively easy.

There is no need of special tools like IDE or compilers. You just need a text editor like notepad++.

Widget is the link between user and yadoms using web interface. Using widget you can drive some devices, read others, etc.

Widget representation is based on knock MVVM pattern. You have to develop view and viewmodel and Yadoms finish the job!

# Files

A widget has following architecture:
* package.json: This file describe your widget,
* view.html: This file represents the view of your widget using knock out syntax,
* viewModel.js: This file represent the viewmodel of your widget using knock out syntax,
* widget.css: This file contains all stylesheet information,
* preview.png: This file contains a little preview image of your widget,
* locales folder: This folder contains all i18n files.

## 1. package.json

This file contains many information about your widget

```
{
	"type": "numeric-display",
	"version": "0.1",
	"releaseType": "beta",
	"author": "yadoms team",
	"url": "http://www.yadoms.com/wiki/widgets/numeric-display.html",
	"credits": "",
        "hasTitle": true,
	"dimensions": {
		"min": {
			"x": 1,
			"y": 1
		},
		"max": {
			"x": 2,
			"y": 1
		},
		"default": {
			"x": 1,
			"y": 1
		}
	},
	"configurationSchema": {
		...
	}
}
```
* type: typename of your widget
* version: version of your widget. The versionning must follow [[Versionning]] process
* releaseType: release type of your widget. The release type must follow [[Versionning]] process
* author: You !
* url: Url of your documentation or your widget page
* credits: contains credits informations about used libraries, etc.
* hasTitle: indicates if the user could define a tiltle to the widget in the configuration (default: false)
* dimensions: This section contains all dimensions information. All dimensions are in blocks units
  * min: It contains x and y min dimension of your widget. By default, min dimensions are 1 x 1 blocks
  * max: It contains x and y max dimension of your widget. By default, max dimensions are not constraint
  * default: It contains x and y default dimension of your widget. By default, it takes the slower dimension as possible
* configurationSchema: It follows [[Configuration]] documentation

## 2. view.html

Widgets are items that display information and support interaction by user.

![](images/widget-details1.png)

A widget has two main parts.
* The header display widget title set by user in configuration and display a toolbar. This toolbar is specified by widget's code.
* The main area where your view will be put in.

The size of widgets are based on blocks. One block size is around 100px. Your widget dimension is constrained on block size (ie: min 1 by 1 and max 2 by 3)

![](images/widget-details2.png)

But your view will don't make exactly a multiple of 100 size. You have to take into account different elements. Here is a schematic that show margin information. An additional margin cause a 1 px margin all aournd your view.

![](images/widget-details3.png)

The dimensions of the view are computed following formulas:

* With toolbar:

> width = (blockSize * 100) - 5

> height = (blockSize * 100) - 30

* Without toolbar:

> width = (blockSize * 100) - 5

> height = (blockSize * 100) - 5

Here is a recapitulative of size applyed on most used dimensions

* With toolbar 

<table>
  <tr>
    <td></td>
    <td colspan = 5>Width of widget</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>1 block</td>
    <td>2 blocks</td>
    <td>3 blocks</td>
    <td>4 blocks</td>
  </tr>
  <tr>
    <td rowspan = 4>Height of widget</td>
    <td>1 block</td>
    <td>95 x 70</td>
    <td>195 x 70</td>
    <td>295 x 70</td>
    <td>395 x 70</td>
  </tr>
  <tr>
    <td>2 blocks</td>
    <td>95 x 170</td>
    <td>195 x 170</td>
    <td>295 x 170</td>
    <td>395 x 170</td>
  </tr>
  <tr>
    <td>3 blocks</td>
    <td>95 x 270</td>
    <td>195 x 270</td>
    <td>295 x 270</td>
    <td>395 x 270</td>
  </tr>
  <tr>
    <td>4 blocks</td>
    <td>95 x 370</td>
    <td>195 x 370</td>
    <td>295 x 370</td>
    <td>395 x 370</td>
  </tr>
</table>


* With toolbar 

<table>
  <tr>
    <td></td>
    <td colspan = 5>Width of widget</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>1 block</td>
    <td>2 blocks</td>
    <td>3 blocks</td>
    <td>4 blocks</td>
  </tr>
  <tr>
    <td rowspan = 4>Height of widget</td>
    <td>1 block</td>
    <td>95 x 95</td>
    <td>195 x 95</td>
    <td>295 x 95</td>
    <td>395 x 95</td>
  </tr>
  <tr>
    <td>2 blocks</td>
    <td>95 x 195</td>
    <td>195 x 195</td>
    <td>295 x 195</td>
    <td>395 x 195</td>
  </tr>
  <tr>
    <td>3 blocks</td>
    <td>95 x 295</td>
    <td>195 x 295</td>
    <td>295 x 295</td>
    <td>395 x 295</td>
  </tr>
  <tr>
    <td>4 blocks</td>
    <td>95 x 395</td>
    <td>195 x 395</td>
    <td>295 x 395</td>
    <td>395 x 395</td>
  </tr>
</table>

This view follows knock out MVVM pattern. So you can use vars in your viewmodel that are directly update into your view.

the following example will display "time" variable into text attribute and set varaible "timeFontSizeCSS" into style attribute of the div
```html
<div class="time-field" data-bind="text: time, style: timeFontSizeCSS"></div>
```
For more information refer to knockout-js documentation at [http://knockoutjs.com/documentation/observables.html](http://knockoutjs.com/documentation/observables.html)

## 3. viewModel.js

This javascript file contains the viewModel of your widget. This viewmodel contains all computing that allows to display values on widget.

The file is always formatted like following:

```javascript
widgetViewModelCtor =

/**
 * Create a ViewModel
 * @constructor
 */
function WidgetViewModel() {
    /**
     * Observable data
     */
    var self = this;
    this.time = ko.observable("00:00");

    this.timeFontSize = ko.observable("1.5em");
    this.timeFontSizeCSS = ko.computed(function () {
        return { "font-size": self.timeFontSize() };
    }, this);

    /**
     * Widget identifier
     */
    this.widget = null;

    /**
     * Initialization method
     * @param widget widget class object
     */
    this.initialize = function (widget) {
        this.widget = widget;
        var target = this;
        /* Custom code here */
    };

    /**
    * Callback for a resized event
    */
    this.resized = function () {
        var width = this.widget.width();
        var height = this.widget.height();
        
        /* Custom code here */
    };

    /**
    * Callback for a configuration changed event
    */
    this.configurationChanged = function () {
        var self = this;

    if ((isNullOrUndefined(this.widget)) || (isNullOrUndefinedOrEmpty(this.widget.configuration)))
        return;

        /* Custom code here */
    }

    /**
    * New acquisition handler
    * @param keywordId keywordId on which new acquisition was received
    * @param data Acquisition data
    */
    this.onNewAcquisition = function (keywordId, data) {
        var self = this;

        /* Custom code here */
    }
};

```

This empty skeleton of widget is a class that contains mandatory methods:
* **initialize(widget)**: This method is called when widget has been created onto the page and must be initialized. The parameter contains the instance of the widget onto the page. It must be saved to be reused all along the life of the widget.

* **resized()**: This method is called when the widget has been ended resized. It is also called during the widget creation.

* **configurationChanged()**: This method is called when the widget has been configured. The configuration is available using "this.widget.configuration" member. It is also called during the widget creation.

* **onNewAcquisition(keywordId, data)**: This method is called when a registered keyword has generated a new data. To see how to register a keyword, see Widget Api below.

## 4. widget.css

This stylesheet must be included by your view using
```html
<link href="widgets/clock/widget.css" rel="stylesheet">
```
This stylesheet contains all style information you need into your widget. To prevent from having same common names like "value" or something else into your class, all your css attributes must be prefixed with the class of your widget name. **Do not use id attributes in your html code. Your widget can be instanciated more than once and your css update won't work.**

```css
.widget-clock .time-field {
    text-align: center;
    top: 10%;
    bottom: 0px;
    left: 0px;
    right: 0px;
}

.widget-clock .date-field {
    margin-left: 10px;
}
```

##5. preview.png

The preview is a little picture unde png format that represent your widget. It can be a logo or a screen capture. This picture will be displayed when choosing a new widget in the list and in the details of your widget in the confirmation dialog before adding a new widget.

In the list items are displayed with a maximum width of 127px x 80px respecting image ratio and in the details page the image is displayed with a maximum height of 100px and a maximum width around 180px depending on your screen resolution (col-md-4 on bootstrap).
So please **use a png image with maximum dimensions of 300px x 190px**.

##6. locales folder

This folder contains all locales files to translate your widget. The default mandatory file is en.json that contains english language text. All texts must be in this file. **Your widget mustn't contains hard coded text** except for debug and log purpose. For more information about i18n, see the section [[Translating Yadoms]]

# API

## Widget API

## Toolbar API

# Documentation

[[Starting the development of a new widget|Starting-a-new-widget]]

[[Let's code !]]

[[Configuration]]

[[Communication]]

[[Examples]]