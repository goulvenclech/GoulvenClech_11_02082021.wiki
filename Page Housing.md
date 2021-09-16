Display a requested houssig offer with all the informations about the place and the owner. If the back end failed, display an Error. If the offer didn't exist, display MissingHousing.

**Useful links :**
* See [HousingPage component](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/pages/Housing.tsx) on Github 📖
* View the [HousingPage tests](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/__test__/housing.test.tsx) 🧪
* Go to [Housing page](https://oc-p11.goulven-clech.dev/housing-c67ab8a7) on live demo 🌍

## Mock up

![Housing page mock up](./assets/housing-mockup.png)
*[See the complete mock up 🖼️](https://www.figma.com/file/bAnXDNqRKCRRP8mY2gcb5p/UI-Design-Kasa-FR)*

## Components

**Effect =>** The Housing Page fetch the back end to get all housings data.

* [Carrousel](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/housing/carrousel.tsx) :  Hero of Housing page, display the housing pictures. Will switch between pictures when the user clicks on the next or previous button

* [HousingHeader](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/housing/housing-header.tsx) : Title, location and tags of a housing

* [HousingOwner](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/housing/housing-owner.tsx) : Title and profile picture of the housing owner

* [HousingRating](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/housing/housing-rating.tsx) : Display the rating of an offer

* [Accordion](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/accordion.tsx) (global) : An accordion element, with a title box, and a content who is showed only on click

* [Error](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/error.tsx) (global) : Display an error

* [MissingHousing](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/housing/missing-housing.tsx) : Inform that the requested housing didn't exist or have been deleted

* [Loader](https://github.com/GoulvenC/GoulvenClech_11_02082021/blob/main/src/components/loader.tsx) (global) : Show a css animation during loading
