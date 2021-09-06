Home page of Kasa, with the company slogan and a masonry diplaying all the housing available.

**Useful links :**
* See [IndexPage component](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/pages/index.tsx) on Github 📖
* View the [IndexPage tests](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/__test__/index.test.tsx) 🧪
* Go to [Index page](https://oc-p11.goulven-clech.dev/) on live demo 🌍

## Mock up

![Index page mock up](./assets/index-mockup.png)
*[See the complete mock up 🖼️](https://www.figma.com/file/bAnXDNqRKCRRP8mY2gcb5p/UI-Design-Kasa-FR)*

## Components

[HeroIndex](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/index/hero-index.tsx) : Hero of the Index Page, displaying an image and the company slogan. **Dep =>** `./assets/images/cover-home.png`

[HousingSection](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/index/housing-section.tsx) : A section wrapping all the housing cards. **Effect =>** Fetch the back end to get all housings data

* [HousingCard](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/index/housing-card.tsx) : Link to a Housing offer, display the cover & title 

* [Error](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/error.tsx) (global) : Display an error

* [Loader](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/loader.tsx) (global) : Show a css animation during loading
