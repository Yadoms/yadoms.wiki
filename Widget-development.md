Develop a widget is relatively easy.

There is no need of special tools like IDE or compilers. You just need a text editor like notepad++.

Widget is the link between user and yadoms using web interface. Using widget you can drive some devices, read others, etc.

Widget representation is based on knock MVVM pattern. You have to develop view and viewmodel and Yadoms finish the job!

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

The size of widgets are based on blocks. One block size is 100px.

![](images/widget-details2.png)

But your view will don't make exactly a multiple of 100 size. You have to take into account different elements. Here is a schematic that show margin information. An additional margin cause a 1 px margin all aournd your view.

![](images/widget-details3.png)

The dimensions of the view are computed following formulas:

> width = (blockSize * 100) - 7
> height = (blockSize * 100) - 32 + ((blockSize - 1) * 5)

Here is a recapitulative of size applyed on most used dimensions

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
    <td>93 x 68</td>
    <td>193 x 68</td>
    <td>293 x 68</td>
    <td>393 x 68</td>
  </tr>
  <tr>
    <td>2 blocks</td>
    <td>93 x 173</td>
    <td>193 x 173</td>
    <td>293 x 173</td>
    <td>393 x 173</td>
  </tr>
  <tr>
    <td>3 blocks</td>
    <td>93 x 278</td>
    <td>193 x 278</td>
    <td>293 x 278</td>
    <td>393 x 278</td>
  </tr>
  <tr>
    <td>4 blocks</td>
    <td>93 x 353</td>
    <td>193 x 353</td>
    <td>293 x 353</td>
    <td>393 x 353</td>
  </tr>
</table>

This view follows knock out MVVM pattern. So you can use vars in your viewmodel that are directly update into your view.

the following example will display "time" variable into text attribute and set varaible "timeFontSizeCSS" into style attribute of the div
```html
<div class="time-field" data-bind="text: time, style: timeFontSizeCSS"></div>
```


[[Sarting the developement of a new widget]]

[[Let's code !]]

[[ToolbarApi]]

[[Configuration]]

[[Communication]]

[[Examples]]