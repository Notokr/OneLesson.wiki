<img width="520" height="112" alt="experimental branch banner" src="https://github.com/user-attachments/assets/3c2e79a0-6dc6-445d-ad69-22d6797635d6" />

# <img width="32" height="32" alt="electronjs logo" src="https://github.com/user-attachments/assets/d06f4dd6-33cb-4fee-af51-b777f2dd3f59" /> Introduction

One Lesson's `experimental` branch uses [electronjs](https://www.electronjs.org).  
This allows for faster development when trying new features. It is not used for the `main` branch because it is slower than flutter, and because I don't want my app to be built only with javascript.

## Structure

The app is made of three main sections:  
<img width="480" height="270" alt="app partitioning" src="https://github.com/user-attachments/assets/293ed626-3a1e-4972-858c-688e84b77698" />

In yellow, there is the `toolbar`. It will be separated in multiple sections, customizable by plugins.  
In green, there is the `sidebar`. It will display advanced options for some tools.  
In blue, there is the `document`. It will be... like... the document... How can this be unclear?

## Structure of the codebase

All of the usefull files are located in the `src/` folder.

### Components

The app is made using components. It is a pretty common pattern, except that here, they are not made using any framework like react etc...  
Each component have a folder with its name in the `components/` folder. In those folders, there is a javascript file named `ol-{component name}.js` as well as a `style.css` file for styling.

<img width="218" height="258" alt="current components folder structure" src="https://github.com/user-attachments/assets/e49eba15-d5b7-470e-ac22-6661ba11c3ad" />

_current `components/` folder structure_

The components are custom HTML elements. To have a more general explaination, you can check [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements) about custom HTML elements.

Here's an example of a component:
```js
class OLPlaceholder extends HTMLElement {
    constructor() {
        super();
    }
}

customElements.define("ol-placeholder", OLPlaceholder);
```

`ol-placeholder` is the name that will be used for the tag. For instance, to use it, you will have to add this to the main HTML page:
```html
<ol-placeholder></ol-placeholder>
```

To add a new component, refer to the [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements) for documentation.

***

<p>
<a href="https://github.com/Notokr/OneLesson/wiki/Experimental-branch-%E2%80%90-0.0-:-home"><img width="371" height="52" alt="previous page" src="https://github.com/user-attachments/assets/2cba16ad-c5d9-4da6-9aed-4ae7c707c2f5" /></a>
<a href=""><img width="285" height="52" alt="next page" src="https://github.com/user-attachments/assets/780e4251-7560-4c96-9f15-2b2f66109e26" /></a>
</p>