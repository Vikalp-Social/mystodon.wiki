# ThemePicker.jsx
This file is mainly responsible for changing the theme of the website. It provides all the functions will allow the user to do so. These function include setting the theme to light/dark mode as well as color conversions (between RGB, HSL and Hex). It ensures persistence of the theme on refresh by storing the `--hue` `--saturation` `--lightness` and `selectedTheme` variables into local storage and updating them whenever there is a change. 

All colors are stored as `HSL(Hue, Saturation, Lightness)` values. The themes and colors are dynamically changed by using CSS variables. By pre-defining certain values of `Saturation` and `Lightness` while changing the value of `Hue` allows us to change the color of the entire site while maintaining a relative theme of colors of all the components being displayed.

<img src="https://github.com/Vikalp-Social/mystodon/assets/125078188/da4244ee-8458-4904-977e-c46b3beb3574" width="700">