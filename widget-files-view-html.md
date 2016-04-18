# view.html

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