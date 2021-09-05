# Welcome to the Kasa wiki!

Kasa is a C2C application for renting apartments. Project 11 of the OpenClassrooms "Front End Developer" course. For this project I'm using [TypeScript](https://www.typescriptlang.org/), [React](https://reactjs.org/) and [React Router](https://reactrouter.com/ ) in a [statically typed](https://fr.wikipedia.org/wiki/Typage_statique) [functional](https://en.wikipedia.org/wiki/Functional_programming) paradigm.

**Documentation :**
- [Home page](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki) ([project organisation](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki#project-organisation) | [repository description](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki#project-organisation) | [installation](https://github.com/GoulvenC/GoulvenClech_11_02082021#installation))
- [technical specifications](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Tech-specifications) ([tech stack](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Tech-specifications#technical-stack) | [about TypeScript](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Tech-specifications#my-opinion-on-typescript) | [class or function components](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Tech-specifications#class-or-functionnal-components))
- Pages specifications : [Index](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Page-Index) | [About](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Page-About) | [Housing](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Page-Housing) | [NotFound](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Page-NotFound)
- [API specifications](GoulvenC/GoulvenClech_11_02082021/wiki/API-specification) ([type description](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Tech-specifications#my-opinion-on-typescript) | [mock-up](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki/Tech-specifications#my-opinion-on-typescript))

**Useful links:**
- [Live demo 🌍](https://oc-p11.goulven-clech.dev) 
- [Repository 📖](https://github.com/GoulvenC/GoulvenClech_11_02082021)
- [Documentation 📑](https://github.com/GoulvenC/GoulvenClech_11_02082021/wiki)
- [Figma mock-up 🖼️](https://www.figma.com/file/bAnXDNqRKCRRP8mY2gcb5p/UI-Design-Kasa-FR)

## Project organisation

![Organisation of all the project pages](./assets/app.drawio.png)

## Repository description

Description of all the files and folders you'll find after cloning the project :

> `assets/images/` : contains placeholder images
>
> `public/` : contains the JSON file mocking the back end
>
> `src/` :
>
> - `/__test__/` : contains all the application tests
>
> - `/components/` : contains the components used in several pages of the application
>
> - `/components/*/` : folder containing the components used by a given page
>
> - `/pages/` : contains all the page components of the application
>
> - `App.tsx` : entry point of [React](https://reactjs.org/), Router logic of the application
>
> - `env.d.ts` : environment variables
>
> `.gitignore` : ignore folders `node_modules/`, `coverage/`, `dist/`, etc
>
> `README.md` : the file you are currently reading
>
> `index.html` : website entry point
>
> `jest.config.js` & `babel.config.js` : config files for [Jest](https://jestjs.io) testing
>
> `package.json` & `yarn.lock` : files used by the package manager [Yarn](https://yarnpkg.com/)
>
> `postcss.config.js` & `tailwind.config.js` : config files [PostCSS](https://github.com/postcss/postcss) (et [TailwindCSS](https://tailwindcss.com/))
>
> `tsconfig.json` : config files [TypeScript](https://www.typescriptlang.org/)
>
> `vite.config.ts` : config files [Vite JS](https://vitejs.dev/)