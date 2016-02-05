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
The size of widgets are based on blocks. One block size is 100px.

![](images/widget-details1.png)
![](images/widget-details2.png)
![](images/widget-details3.png)

The dimensions of the view are computed following formulas:

> width = (blockSize * 100) - 7


> height = (blockSize * 100) - 32 + ((blockSize - 1) * 5)


[[Sarting the developement of a new widget]]

[[Let's code !]]

[[ToolbarApi]]

[[Configuration]]

[[Communication]]

[[Examples]]