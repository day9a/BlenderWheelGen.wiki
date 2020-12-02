## Welcome to the Blender Wheel Generator guide!

Wheel Generator - blender addon for fast and easily generate unique wheels with user customization. This project was started from funny idea is try to pack maximum variety wheel disk in one script, but it turned to be a little harder than one script.


### Installation:
* Open menu "Edit" > "Preferences" > "Add-ons" > "Install"
* Find WheelGen.zip in file browser and click "Install Add-on"
* Click on checkbox for activate addon
* Check Wheel-menu on sidebar

![](https://s112vla.storage.yandex.net/rdisk/b4289cf47a226e46bbe67689a2075686933d13101e31292d59cc008551eb1616/5fc6e175/-f_y0Kd48G83p_xad2c-cOXnzGlNblymesof7P4S0TX4NXetYh5eG7z775p9mvL-gbWXOo3vFDGopmMpzeKljw==?uid=0&filename=1.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=13878&hid=ba1228bdf7d6f452530186475d80ff1b&media_type=image&tknv=v2&etag=f472248462d8e9153b67ff8724d8d533&rtoken=FnUHV86KQu2J&force_default=no&ycrid=na-b321d602e03a9960e593765f6e5ddbaf-downloader11e&ts=5b5706db38740&s=5f87f4bf7ec610bee069b7be0fc54e8226a74810c46c733519be0aea28636972&pb=U2FsdGVkX1-5YoNhjT9MSX6FuPjbiCVem4014abIBzPYPJPOZ7zjc_o7eh4GMvVWz4Qr6cvA61oVlO5gcB5nH9AkHSlyM2Yrc6I3yTP4r8c)

* Getting started video: https://www.youtube.com/watch?v=d8MG1HNGvxU

***

### Edit wheel geometry:
* **Generate** wheel first
* Configure shape parameters with sliders  
    *  _diameter and widht values in meters_
    *  _use manual input into sliders allow out of range value_
* **Apply changes** to change shape
* **Save in scene** or just move out wheel from center to save 
    *  _cannot edit geometry after save_

![wheel menu](https://s576sas.storage.yandex.net/rdisk/752c0073421f127715f688a87abe5c3e5572b8d21c84d6a037a597b48f99365e/5fc6e251/-f_y0Kd48G83p_xad2c-cC2cA5TFRmeohyi51w_2pGM3UO9Yl2Ynr8gf4NGI-OXv9YCdlNsyCNDuDyUQDtB_uQ==?uid=0&filename=2.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=27913&hid=b972446509893527ab82260b42b472fc&media_type=image&tknv=v2&etag=e4d12a118d90535094ea8616ecf3f2ba&rtoken=M1JjG1pIvNOY&force_default=no&ycrid=na-a718474cec69eb7006c9152c888c91e7-downloader16h&ts=5b5707ad07640&s=f31e74e8c5bd60e8d6d7bd5dcf06fba0458525b01f9fe69574a5f915cc488760&pb=U2FsdGVkX1-3xNJSRB7JyMrDiIRbsZILrwiaDAuFWfqrqZrQ7cLfQlfDzhLBrinVNTFLnWKNRHyMBtaoA1NnY0_FcRy4Y2ceGqon8FtzRK0)

* Uncheck **Highpoly** to reduce polygons
* Uncheck **Materials** to remove mats
* **Apply changes** to apply
*  Fix shading with **AutoSmooth** and **Angle**
    *  _active Highpoly checkbox automatically create bevel and subdive modifiers_
    *  _switch on modifiers for best tyre and disk shading_
    *  _adjust modifiers and angles to get more sharper or more round disk edges_

![](https://s40vla.storage.yandex.net/rdisk/64bcea00e4fd39577eaaf0457bec843b3d4b12718dcb002980f44b71a8d1a318/5fc6ee8e/-f_y0Kd48G83p_xad2c-cIhyN0yO3oK6_tu1N04SfUkItWSnVm0C5EBnouNB8yD0rEnSjvk0kPBEapLbPjVYuA==?uid=0&filename=5.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=10618&hid=ef38e0dca0f536b181a3300275a0c9ed&media_type=image&tknv=v2&etag=b6848fc31792956ac426b16d28463b72&rtoken=8xFbwJUpT7ae&force_default=no&ycrid=na-8d21f0695a7128d0dcf1a4ae352324f1-downloader17e&ts=5b571358e3f80&s=c5e026e442eb3ef0ad529aeb1e0b6b35147536b5a8a37eaaf3081907036d2373&pb=U2FsdGVkX18nIH3M_5W62U4agfwtIbhE17rvi-mZOitewTZm0kPxltkU9YmXUydDeiwrCKaaAScvmp_I98MaXLbSephjTwAGt64cs56AtxI)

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
 
 

![](https://s33vla.storage.yandex.net/rdisk/0fe3bf998fa61ea2d591f92cb61f719fa5fa09735ea8d47e66e7f28df64edd89/5fc6f02f/-f_y0Kd48G83p_xad2c-cBXKUVaH6XmDzLKC797hplPglRVR1oUh909e8QqP7fFwCCY4ZYn0UC_lPGedCv98ww==?uid=0&filename=3.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=24316&hid=91acc047cde220f6fb91743c1c5376f5&media_type=image&tknv=v2&etag=ec0f3ccedadc45c9b5bea1132e521cae&rtoken=v6AOkJyBtWqJ&force_default=no&ycrid=na-6901590d4f4daf80aba0b014b3cd7346-downloader24f&ts=5b5714e6929c0&s=76ad1a801808d165752b13243cfd25ec81c9411c3813b2fab310026be53cc816&pb=U2FsdGVkX19l1TrTXoaexa8GVAnXim5_UO93AtOKqFggNsPfo6-QXKo_3kJVCPlXASrZw6WNSvmX98KEIMj4Xotv5eIegyDVBA1jfwyfgUk)


![](https://s323vla.storage.yandex.net/rdisk/29a7cf2db95d6a9043843ccebcd1384fd23279b12f261fbaedacaed7a596a573/5fc6f04c/-f_y0Kd48G83p_xad2c-cMWqTQhO6O6Eo8z7Wud4sfOzY-Emg6qo4-Rw1pdn8drgNkmV26hZ41OZNhyMBViCMw==?uid=0&filename=4.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=33038&hid=9fb30b85ea2316f881229b97b7c08705&media_type=image&tknv=v2&etag=997f1f14fa3a53ef4018152580940e96&rtoken=kb2q8rc8NgMM&force_default=no&ycrid=na-64a94c5d03f2ed94430a8b9ed8d523a4-downloader24f&ts=5b5715023ab00&s=86ca6bc555aeaadb35db3851fe0a274e78424e3804176a24ee4538bddf53cbdb&pb=U2FsdGVkX18ljrKoUO025CDftJ4zrZrr6138Q1qgmcfpkH9Cx7ZNTu43nsEDA221gg1dCjh0566Hy3IS1vwfybD_fnNkiGn_jm4sagzhHf4)

***

### Additional:
* Known issue
    *  _Using ctrl+z instantly after generation may crash blender. Please save your scene in time_
    *  _Sometimes "Apply changes" failed first time, please try it again_
    *  _This is a beta version, if you find an issue, email me at liubushkin.denis@gmail.com_
    *  _direction of rotation x+ (forward)_
    *  _Blender versions 2.83+, 2.9+_