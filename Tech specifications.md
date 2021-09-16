All about the technical specifications of the kasa application.

## Technical stack

Kasa is based on [React](https://reactjs.org/), [React Router](https://reactrouter.com/) and [TypeScript](https://www.typescriptlang.org/). I use the Front End development tool [Vite](https://vitejs.dev/) as well as the package manager [Yarn](https://yarnpkg.com/). To manage styles I use [PostCSS](https://github.com/postcss/postcss) with plugins [TailwindCSS](https://tailwindcss.com/) ([JIT](https://tailwindcss.com/docs/just-in-time-mode)) and [autoprefixer](https://github.com/postcss/autoprefixer). Testing with [Jest](https://jestjs.io) and [TS-Jest](https://github.com/kulshekhar/ts-jest).

## My opinion on React

J'avais rapidement essayé [React](https://reactjs.org/) il y a un moment mais ceci est mon premier vrai projet avec. Comparé à [Vue](https://vuejs.org/) je trouve qu'il reste des problèmes de performances, que la courbe d'apprentissage est plus rude et je ne suis pas convaincu par les Hooks (bien qu'ils permettent d'isoler les effets)... Mais à coté de ça, j'ai pu profiter d'un écosystème riche, avec beaucoup de ressources, une très bonne intégration VS Code et avec [TypeScript](https://www.typescriptlang.org/) (meilleure que celle de [Vue](https://vuejs.org/) à l'époque où j'avais essayé), et réaliser une SPA moderne très rapidement et avec des composants bien plus lisibles et épurés qu'en JS Vanilla !

## My opinion on TypeScript

Concernant le typage statique avec [TypeScript](https://www.typescriptlang.org/), j'y ai trouvé plusieurs avantages : 
-> Déléguer au compilateur le soin de vérifier qu'il n'y a pas d'erreurs de types, plutôt que compter sur sa vigilance ou sur des tests que l'on aurait écrit
-> Documenter son code, en indiquant le type des variables, l'interface des objets et le type de retour d'une fonction... Ce qui le rend plus lisible et maintenable 
-> L'intégration à l'IDE (dans mon cas VS Code) est très bien faite et rend l'écriture de code très agréable

Néanmoins, je ne suis pas pleinement convaincu par [TypeScript](https://www.typescriptlang.org/) : Premièrement il ne règle pas tout les problèmes de design de JavaScript, par exemple toutes les strutures de données restent mutables. Deuxièmement, ses "unions" sont en fait des variants non-discriminants, qui n'ont pas "conscience" du type qu'elles contiennent (contrairement à des variants discriminants ou types sommes) ce qui empêche de les utiliser pour faire des Switch logiques, nous privant donc d'un des outils les plus pratiques du typage statique.

## Class or functionnal components

Notamment, j'ai beaucoup apprécié les composants fonctionnels, qui sont selon moi plus lisibles, plus maintenable (grâce à l'isolement des effets) et plus testables que les composants de classes. De fait, alors que le projet était demandé en composants classes, je pense qu'il s'agirait d'un mauvais choix en terme de maintenabilité et que cela risque de se transformer en dette technique (car [React](https://reactjs.org/) semble pousser vers les composants fonctionnels) : c'est pourquoi j'ai réalisé l'application uniquement en composant fonctionnel, et que je ferais une branche où je traduirais les principaux composants en classes, afin de comparer durant la soutenance et convaincre de mon choix.
