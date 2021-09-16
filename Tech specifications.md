All about the technical specifications of the kasa application.

## Technical stack

Kasa is based on [React](https://reactjs.org/), [React Router](https://reactrouter.com/) and [TypeScript](https://www.typescriptlang.org/). I use the Front End development tool [Vite](https://vitejs.dev/) as well as the package manager [Yarn](https://yarnpkg.com/). To manage styles I use [PostCSS](https://github.com/postcss/postcss) with plugins [TailwindCSS](https://tailwindcss.com/) ([JIT](https://tailwindcss.com/docs/just-in-time-mode)) and [autoprefixer](https://github.com/postcss/autoprefixer). Testing with [Jest](https://jestjs.io) and [TS-Jest](https://github.com/kulshekhar/ts-jest).

## My opinion on React

I had quickly tried [React](https://reactjs.org/) a while ago but this is my first real project with it. Compared to [Vue](https://vuejs.org/) I find that there are still performance issues, that the learning curve is steeper and I'm not yet fully convinced by Hooks.. But besides that, I was able to take advantage of a rich ecosystem, with a lot of resources, a very good VS Code integration and with [TypeScript](https://www.typescriptlang.org/) (better than with [Vue](https://vuejs.org/) at the time I had tried), and realize a modern SPA very quickly and with components much more readable and simple than in JS Vanilla! 

## My opinion on TypeScript

Regarding static typing with [TypeScript](https://www.typescriptlang.org/), I found several advantages:
-> Delegate to the compiler the task of checking that there are no type errors, rather than relying on its own vigilance or on tests that we have written
-> Document your code, indicating the type of variables, the interface of the objects and the return type of a function.. which makes it more readable and maintainable
-> The integration with the IDE (in my case VS Code) is very well done and makes writing code very pleasant (errors occure while you're writting and are very explicit)

Noneless, I am not fully convinced by [TypeScript](https://www.typescriptlang.org/):
-> Firstly it's still JavaScript, you still can't do a modulo easly, it's still hard to do proper functionnal programming, and data structure are still very poor (everything are hash tables in JS, so for example an array is not really an array, but a list-like hash table, heterogeneous and mutable)
-> Second, TypeScript doesn't have really rich types, like for example its "unions" are in fact non-discriminating variants, which are not "aware" of the type they contain (unlike discriminant variants or sum types) which prevents them from being used to make easy, fun and powerful logical switches on type. And that's sad.

## Class or functionnal components

Bla bla bla
