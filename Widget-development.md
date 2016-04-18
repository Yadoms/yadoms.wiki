Develop a widget is relatively easy.

There is no need of special tools like IDE or compilers. You just need a text editor like notepad++.

Widget is the link between user and yadoms using web interface. Using widget you can drive some devices, read others, etc.

Widget representation is based on knock MVVM pattern. You have to develop view and viewmodel and Yadoms finish the job!

A widget has following architecture:
    * [[package.json|widget-files-package-json]]: This file describe your widget,
    * [[view.html|widget-files-view-html]]: This file represents the view of your widget using knock out syntax,
    * [[viewModel.js|widget-files-view-model-js]]: This file represent the viewmodel of your widget using knock out syntax,
    * [[widget.css|widget-files-widget-css]]: This file contains all stylesheet information,
    * [[preview.png|widget-files-preview-png]]: This file contains a little preview image of your widget,
    * [[locales|widget-files-locales]]: This folder contains all i18n files.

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

Your view is contained in a <div> that have following css attributes:

```css
.panel-widget-body {
    padding: 0;
    overflow: hidden;
    flex: 1;
    width: 100%;
    position: relative;
    display: flex;
    flex-direction: column;
}
```
CSS flex has been used to help your to make your widget flexible to resize. Use as much as possible flex and relative size to help your widget to be resized.

To make resize easier, you can use "textfit" class in your text fields. This class indicates that the text font must be changed to fit the container. With that class, your text will grow when your widget will be resized.

```html
<div class="time-field textfit" data-bind="text: time"></div>
```

If your text field can't be fitted to its parent (ie for a inline element), you can use "textfit textfit-in parent" class to indicate to take the parent height and width and not the current element

```html
<i class="textfit textfit-in-parent" data-bind="css: conditionClass"></i>
```

## 3. viewModel.js

This javascript file contains the viewModel of your widget. This viewmodel contains all computing that allows to display values on widget.

The file is always formatted like following:

```javascript
widgetViewModelCtor =

/**
 * Create a ViewModel
 * @constructor
 */
function widgetViewModel() {
    /**
     * Observable data
     */
    var self = this;
    this.time = ko.observable("00:00");
    this.date = ko.observable("");

    /**
     * Initialization method
     * @param widget widget class object
     */
    this.initialize = function () {
        var self = this;

    //toolbar API initialization
    self.widgetApi.toolbar({
            activated: false
        });
        /* Custom code here */
    };

    /**
    * Callback for a resized event
    */
    this.resized = function () {
        var width = this.widget.getWidth();
        var height = this.widget.getHeight();
        
        /* Custom code here */
    };

    /**
    * Callback for a configuration changed event
    */
    this.configurationChanged = function () {
        var self = this;

    if ((isNullOrUndefined(self.widget)) || (isNullOrUndefinedOrEmpty(self.widget.configuration)))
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

This empty skeleton of widget is a class that contains a mandatory method:
* **initialize()**: This method is called when widget has been created onto the page and must be initialized. The widget object is accessible from "this.widget" member.

It also contains optionnal methods:

* **resized()**: This method is called when the widget has been ended resized. It is also called during the widget creation.

* **configurationChanged()**: This method is called when the widget has been configured. The configuration is available using "this.widget.configuration" member. It is also called during the widget creation.

* **onNewAcquisition(keywordId, data)**: This method is called when a registered keyword has generated a new data. To see how to register a keyword, see Widget Api below.

All of these methods must return immediately. If they contains deffered treatment they must return a promise. If this object is returned, the Application will wait for the end of the promise to continue running the widget.

```javascript
       /**
        * Initialization method
        */
       this.initialize = function () {

           var self = this;
           var d = new $.Deferred();

           self.widgetApi.loadLibrary([
               "libs/highstock/js/highstock.js",
               "libs/highstock/js/highcharts-more.js",
               "libs/highstock/js/modules/exporting.js",
               "libs/highcharts-export-clientside/js/highcharts-export-clientside.min.js"
           ]).done(function () {

               //toolbar initilization
               self.widgetApi.toolbar({
                   activated: true,
                   displayTitle: true,
               });

               /* Custom code here */

               //resolve promise
               d.resolve();
           });
           //returns the promise
           return d.promise();
       };
```

## 4. widget.css

This stylesheet is automatically loaded for your widget

This stylesheet contains all style information you need into your widget. To prevent from having same common names like "value" or something else into your class, all your css must be prefixed with a class named widget-[your widget name].

 **Do not use id attributes in your html code. Your widget can be instanciated more than once and your css update won't work.**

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

This API help you to develop your widget.
The widget API is accessible from "this.widgetApi" member.
Here is the list of all method avalable in the API

### find(selector)
This method is equivalent to jquery find() method ([https://api.jquery.com/find/](https://api.jquery.com/find/)) but look only in your widget instance. 
The query is faster and only matching selector in the current instance of your widget will be returned.

### getKeywordInformation(keywordId)
This method asks for all information about the keyword. The method returns a promise. 

```javascript
    //we get the unit of the keyword
    self.widgetApi.getKeywordInformation(self.widget.configuration.device.keywordId)
    .done(function (keyword) {
        self.unit($.t(keyword.units));
    });
```

###registerKeywordAcquisitions(keywordIds)
This method sets all keywords you want your widget will be notified for. the parameter could be an int or an array of int for many keywords.
**This method must be used in configurationChanged() method because the keywords to listen may have changed after the user change the configuration.** So, before entering this method, the keywords to listen for this widget instance are cleared.

```javascript
    self.widgetApi.registerKeywordAcquisitions(device.content.source.keywordId);
```

###loadLibrary(libraryNames)
This method allow you to load any javascript library file. Library files could be "standard" libraries (see in www/libs) directory of self embedded libraries in your widget directory.

```javascript
     /**
      * Initialization method
      * @param widget widget class object
      */
    this.initialize = function () {
        var self = this;
        var d = new $.Deferred();

        self.widgetApi.loadLibrary([
            "widgets/counter-display/lib/odometer-0.4.6/odometer.js"
        ]).done(function () {
                //we configure the toolbar
                self.widgetApi.toolbar({
                    activated: true,
                    displayTitle: true,
                    batteryItem: true
                });
                d.resolve();
        });
        return d.promise();
    };
```

###loadCss(cssFiles)
This method allow you to load any style css file. Css files must be embedded into your widget directory.

```javascript
     /**
      * Initialization method
      * @param widget widget class object
      */
    this.initialize = function () {
        var self = this;
        var d = new $.Deferred();

        self.widgetApi.loadCss([
            ""widgets/counter-display/lib/odometer-0.4.6/themes/odometer-theme-car.css""
        ]).done(function () {
                //we configure the toolbar
                self.widgetApi.toolbar({
                    activated: true,
                    displayTitle: true,
                    batteryItem: true
                });
                d.resolve();
        });
        return d.promise();
    };
```
###toolbar(options)
This method configure the toolbar of your widget. options is a json field that have following structure:

```javascript
var options = {
    activated: true,
    displayTitle: true,
    items: [....],
    batteryItem: true
};
```

All fields are optionnals.

| field                   | data type     | description | default value |
|-------------------------|---------------|-------------|---------------|
|activated | boolean | Indicates if the toolbar is visible or not | false|
|displayTitle| boolean | Indicates if the title is displayed or not | true |
|items| array | Contains the list of items to display in the toolbar | [] |
|batteryItem| boolean | Indicates if the standard battery icon is displayed or not (You must call configureBatteryIcon() method in your configurationChanged() method implementation | false |

####Items
This array contains whole items you want to see in your toolbar. There is two kinds of items: custom or separator.
Separator item has no parameters and indicate the you just want to add a vertical separation between many other items.
Custom item takes in parameter the html code you want to insert. To keep homogeneous widgets, you can use following css classes: 
* widget-toolbar-button and widget-toolbar-pressed-button for buttons
* widget-toolbar-element for text elements

```javascript

self.widgetApi.toolbar({
                   activated: true,
                   displayTitle: true,
                   items: [
                   { custom: "<div class=\"widget-toolbar-button range-btn\" interval=\"HOUR\"><span data-i18n=\"widgets/chart:navigator.hour\"/></div>" },
                   { custom: "<div class=\"widget-toolbar-button range-btn\" interval=\"DAY\"><span data-i18n=\"widgets/chart:navigator.day\"/></div>"},
                   { custom: "<div class=\"widget-toolbar-button range-btn\" interval=\"WEEK\"><span data-i18n=\"widgets/chart:navigator.week\"/></div>"},
                   { custom: "<div class=\"widget-toolbar-button range-btn\" interval=\"MONTH\"><span data-i18n=\"widgets/chart:navigator.month\"/></div>"},
                   { custom: "<div class=\"widget-toolbar-button range-btn\" interval=\"HALF_YEAR\"><span data-i18n=\"widgets/chart:navigator.half_year\"/></div>"},
                   { custom: "<div class=\"widget-toolbar-button range-btn\" interval=\"YEAR\"><span data-i18n=\"widgets/chart:navigator.year\"/></div>" },
                   { separator: ""},
                   { custom: "<div class=\"widget-toolbar-button export-btn dropdown\">" +
                                "<a id=\"chartExportMenu" + self.widget.id + "\" data-target=\"#\" class=\"widget-toolbar-button export-btn dropdown\" role=\"button\" data-toggle=\"dropdown\" aria-haspopup=\"true\" aria-expanded=\"false\">" +
                                    "<span class=\"fa fa-bars\"/>" +
                                "</a>" +
                                "<ul class=\"dropdown-menu\" aria-labelledby=\"chartExportMenu" + self.widget.id + "\">" +
                                    "<li><span class=\"print-command\" data-i18n=\"widgets/chart:export.print\"></span></li>" +
                                    "<li role=\"separator\" class=\"divider\"></li>" +
                                    "<li><span class=\"export-command\" data-i18n=\"widgets/chart:export.png\" mime-type=\"image/png\"></span></li>" +
                                    "<li><span class=\"export-command\" data-i18n=\"widgets/chart:export.jpeg\" mime-type=\"image/jpeg\"></span></li>" +
                                    "<li><span class=\"export-command\" data-i18n=\"widgets/chart:export.svg\" mime-type=\"image/svg+xml\"></span></li>" +
                                    "<li><span class=\"export-command\" data-i18n=\"widgets/chart:export.csv\" mime-type=\"text/csv\"></span></li>" +
                                    "<li><span class=\"export-command\" data-i18n=\"widgets/chart:export.xls\" mime-type=\"application/vnd.ms-excel\"></span></li>" +
                                "</ul>" +
                             "</div>"
                       }
                   ]
               });
```

This code sample will generate following result

![](images/widget-toolbar-preview.png)

###configureBatteryIcon(deviceId)
**This method must be used in configurationChanged() method**
It is used to tell which device could maybe contain a "battery" capacity. If this device has it, the widget Api will automatically grab it and display a battery icon of the top left of the toolbar. the battery icon depends on the real battery keyword value.

###fitText()
This method ask to the widget Api to re-compute the font size of each text element in your widget. This is done on each major changes of your widget, but if you have any timer or something else that could change text in your widget, you can call it manually using this method.

###notify(message, gravity, timeout)
This method is used to show a yadoms notification. A message is displayed with a gravity during a certain amount of time.
Yadoms is using noty engine. More information about a noty can be found here: [http://ned.im/noty](http://ned.im/noty)
*message: Text of the notification (mandatory). It could contains some html code in case of more complex noty

*gravity: Gravity of the message (default: information). Values: "information", "alert", "success", "error", "warning", "confirm"

*timeout: Timeout in ms of your notification. (default: 4s). It will automatically disappear after timeout. Use -1 to prevent timeout

The method returns a noty object that you could use as is.

# Documentation

[[Starting the development of a new widget|Starting-a-new-widget]]

[[Let's code !]]

[[Configuration]]

[[Communication]]

[[Examples]]