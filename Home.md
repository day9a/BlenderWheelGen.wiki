## Welcome to the Blender Wheel Generator guide!

### Installation:
* Open menu "Edit" > "Preferences" > "Add-ons" > "Install"
* Find WheelGen.zip in file browser and click "Install Add-on"
* Click on checkbox for activate addon
* Check Wheel-menu on sidebar

![](https://s112vla.storage.yandex.net/rdisk/b4289cf47a226e46bbe67689a2075686933d13101e31292d59cc008551eb1616/5fc6e175/-f_y0Kd48G83p_xad2c-cOXnzGlNblymesof7P4S0TX4NXetYh5eG7z775p9mvL-gbWXOo3vFDGopmMpzeKljw==?uid=0&filename=1.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=13878&hid=ba1228bdf7d6f452530186475d80ff1b&media_type=image&tknv=v2&etag=f472248462d8e9153b67ff8724d8d533&rtoken=FnUHV86KQu2J&force_default=no&ycrid=na-b321d602e03a9960e593765f6e5ddbaf-downloader11e&ts=5b5706db38740&s=5f87f4bf7ec610bee069b7be0fc54e8226a74810c46c733519be0aea28636972&pb=U2FsdGVkX1-5YoNhjT9MSX6FuPjbiCVem4014abIBzPYPJPOZ7zjc_o7eh4GMvVWz4Qr6cvA61oVlO5gcB5nH9AkHSlyM2Yrc6I3yTP4r8c)


### Edit wheel geometry:
* Generate wheel first
* Configure shape parameters
* Click "Apply changes" to change shape
* Click "Save in scene" or  just move out wheel from center to save
_(cannot edit geometry after save)_

![wheel menu](https://s576sas.storage.yandex.net/rdisk/752c0073421f127715f688a87abe5c3e5572b8d21c84d6a037a597b48f99365e/5fc6e251/-f_y0Kd48G83p_xad2c-cC2cA5TFRmeohyi51w_2pGM3UO9Yl2Ynr8gf4NGI-OXv9YCdlNsyCNDuDyUQDtB_uQ==?uid=0&filename=2.jpg&disposition=inline&hash=&limit=0&content_type=image%2Fjpeg&owner_uid=0&fsize=27913&hid=b972446509893527ab82260b42b472fc&media_type=image&tknv=v2&etag=e4d12a118d90535094ea8616ecf3f2ba&rtoken=M1JjG1pIvNOY&force_default=no&ycrid=na-a718474cec69eb7006c9152c888c91e7-downloader16h&ts=5b5707ad07640&s=f31e74e8c5bd60e8d6d7bd5dcf06fba0458525b01f9fe69574a5f915cc488760&pb=U2FsdGVkX1-3xNJSRB7JyMrDiIRbsZILrwiaDAuFWfqrqZrQ7cLfQlfDzhLBrinVNTFLnWKNRHyMBtaoA1NnY0_FcRy4Y2ceGqon8FtzRK0)



- Adjust shader with sliders
- Select tyre for adjust tyre and disk for adjust disk
- Separate materials for tyre and disk
(but some parameters are related)


- Click "Save Disk material" to make material unique
- Click "Save Tyre material" to make material unique
(may adjust each unique material)

- Unclick "Highpoly" to reduce polygons
- Unclick "Materials" to remove mats
- "Apply changes" to apply

- "Repeat last wheel" to make same wheel and edit it
(it show up after save previous wheel)

- Fix shading with AutoSmooth and Angle

- Active "Highpoly" checkbox automatically create bevel and subdive modifiers
- Switch on modifiers for best tyre and disk shading
- Adjust modifiers and angles to get more sharper or more round disk edges 

- Use manual input into sliders allow out of range value  


- Edit both shaders in Shader editor
- Connect "Full bump" to Normal input for improved dirt/water bumping
(more requirement to graphics card)

- Edit "Tyre seams" in tyre material
- Edit "Random seed" to randomize dirt, worn, rust

- Rotate your wheel and enjoy it!
(direction of rotation x+ (forward))

