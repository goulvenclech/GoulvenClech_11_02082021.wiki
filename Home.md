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

> `assets/images/` : contient les images placeholders
>
> `public/` : contient le fichier JSON mockant le back end
>
> `src/` :
>
> - `/__test__/` : contient tout les tests de l'application
>
> - `/components/` : contient les composants utilisés dans plusieurs pages de l'application
>
> - `/components/*/` : dossier contenant les composants utilisés par une page donnée
>
> - `/pages/` : contient tout les composants pages de l'application
>
> - `App.tsx` : point d'entrée de [React](https://reactjs.org/), logique Router de l'application
>
> - `env.d.ts` : variables d'environnements
>
> `.gitignore` : ignore les dossiers `node_modules/`, `coverage/`, `dist/`, etc
>
> `README.md` : le fichier que vous lisez actuellement
>
> `index.html` : point d'entrée du site
>
> `jest.config.js` & `babel.config.js` : fichiers config pour les tests [Jest](https://jestjs.io)
>
> `package.json` & `yarn.lock` : fichiers utilisés par le gestionnaire de paquet [Yarn](https://yarnpkg.com/)
>
> `postcss.config.js` & `tailwind.config.js` : fichiers config de [PostCSS](https://github.com/postcss/postcss) (et [TailwindCSS](https://tailwindcss.com/))
>
> `tsconfig.json` : fichier config de [TypeScript](https://www.typescriptlang.org/)
>
> `vite.config.ts` : fichier config de [Vite JS](https://vitejs.dev/)