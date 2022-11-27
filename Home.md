## Welcome to the Blender Wheel Generator guide!

Wheel Generator - blender addon for fast and easily generate unique wheels with user customization. This project was started from funny idea is try to pack maximum variety wheel disk in one script, but it turned to be a little harder than one script.


### Installation:
* Open menu "Edit" > "Preferences" > "Add-ons" > "Install"
* Find WheelGen.zip in file browser and click "Install Add-on"
* Click on checkbox for activate addon
* Check Wheel-menu on sidebar

![](https://github.com/p47p47/Python/blob/main/github/WheelGenGuidePics/1.jpg)
![](http://drive.google.com/uc?export=view&id=13cyvT_ejn8ZW0JsWMnIk6CBmk2GTe48K)

* Getting started video: https://www.youtube.com/watch?v=ePZPkxoUPiI

***

### Edit wheel geometry:
* **Generate** wheel first
* Configure shape parameters with sliders  
    *  _diameter and widht values in meters_
    *  _use manual input into sliders allow out of range value_
* **Apply changes** to change shape
* **Save in scene** or just move out wheel from center to save 
    *  _cannot edit geometry after save_

![wheel menu](https://github.com/p47p47/Python/blob/main/github/WheelGenGuidePics/2.jpg)
![](http://drive.google.com/uc?export=view&id=1RP9KmUiy2Wluxz-mcamYHtInhlBbp82w)

* Uncheck **Highpoly** to reduce polygons
* Uncheck **Materials** to remove mats
* **Apply changes** to apply
*  Fix shading with **AutoSmooth** and **Angle**
    *  _active Highpoly checkbox automatically create bevel and subdive modifiers_
    *  _switch on modifiers for best tyre and disk shading_
    *  _adjust modifiers and angles to get more sharper or more round disk edges_

![](https://github.com/p47p47/Python/blob/main/github/WheelGenGuidePics/5.jpg)
![](http://drive.google.com/uc?export=view&id=1oT2oM3LzcU83e0pkz0nZMj11EWqEA8sn)

* **Repeat last wheel** to make same wheel and edit it
    *  _it show up after save previous wheel_


***

### Edit wheel material:
* Adjust shader with sliders
* Select tyre for adjust tyre and disk for adjust disk  
    *  _separate materials for tyre and disk_ 
    *  _but some parameters are related (dirt, dust, wet, tint)_  
* Click **Save Disk material** or **Save Tyre material** to make material unique and save it  
    *  _may adjust each unique material for few wheels_
    *  _edit "Tyre seams" in tyre material_
    *  _edit "Random seed" to randomize dirt, worn, rust_
    *  _edit both shaders in Shader editor_
    *  _connect "Full bump" to Normal input for improved dirt/water bumping_
    *  _bump more requirement to graphics card_
 
 

![](https://github.com/p47p47/Python/blob/main/github/WheelGenGuidePics/3.jpg)
![](http://drive.google.com/uc?export=view&id=1CPNPxFJPYvOqpaBPBvJv2YcTHgp2nzIA)


![](https://github.com/p47p47/Python/blob/main/github/WheelGenGuidePics/4.jpg)
![](http://drive.google.com/uc?export=view&id=1pCvY2s1mW6UOl3zBVxIg3fxs7YdjXOXy)

***

### Additional:
* Blender versions 2.83+, 2.9+
* Direction of rotation x+ (forward)
* Known issues:
    *  _Using ctrl+z instantly after generation may crash blender. Please save your scene in time_
    *  _Sometimes "Apply changes" failed first time, please try it again_
* This is a beta version, if you find an issue, email me at liubushkin.denis@gmail.com
