All about the technical specifications of the kasa application.

## Technical stack

Kasa is based on [React](https://reactjs.org/), [React Router](https://reactrouter.com/) and [TypeScript](https://www.typescriptlang.org/). I use the Front End development tool [Vite](https://vitejs.dev/) as well as the package manager [Yarn](https://yarnpkg.com/). To manage styles I use [PostCSS](https://github.com/postcss/postcss) with plugins [TailwindCSS](https://tailwindcss.com/) ([JIT](https://tailwindcss.com/docs/just-in-time-mode)) and [autoprefixer](https://github.com/postcss/autoprefixer). Testing with [Jest](https://jestjs.io) and [TS-Jest](https://github.com/kulshekhar/ts-jest).

## My opinion on React

I had quickly tried [React](https://reactjs.org/) a while ago but this is my first real project with it. Compared to [Vue](https://vuejs.org/) I find that there are still performance issues, that the learning curve is steeper and I'm not yet fully convinced by Hooks.. But besides that, I was able to take advantage of a rich ecosystem, with a lot of resources, a very good VS Code integration and with [TypeScript](https://www.typescriptlang.org/) (better than with [Vue](https://vuejs.org/) at the time I had tried), and realize a modern SPA very quickly and with components much more readable and simple than in JS Vanilla!

(We'll talk more about React components later, but first, a word about [TypeScript](https://www.typescriptlang.org/))

## My opinion on TypeScript

Regarding static typing with [TypeScript](https://www.typescriptlang.org/), I found several advantages:
- Delegate to the compiler the task of checking that there are no type errors, rather than relying on its own vigilance or on tests that we have written
- Document your code, indicating the type of variables, the interface of the objects and the return type of a function.. which makes it more readable and maintainable
- The integration with the IDE (in my case VS Code) is very well done and makes writing code very pleasant (errors occure while you're writting and are very explicit)

Noneless, I am not fully convinced by [TypeScript](https://www.typescriptlang.org/):
- First, it's still JavaScript, you still can't do a modulo easly, it's still hard to do proper functionnal programming, and data structure are still very poor (everything are hash tables in JS, so for example an array is not really an array, but a list-like hash table, heterogeneous and mutable)
- Second, TypeScript doesn't have really rich types, like for example its "unions" are in fact non-discriminating variants, which are not "aware" of the type they contain (unlike discriminant variants or sum types) which prevents them from being used to make easy, fun and powerful logical switches on type. And that's sad.

## Class or functionnal components

Also about [React](https://reactjs.org/), I really appreciated the function components which have many advantages in my opinion over the old class components, but also enforce some good practices for the future.

- First, the functions are much more readable. The classes required a lot of verbosity, in particular because of the use of "this" but also by lack of syntactic sugar and by problems of integrations with [TypeScript](https://www.typescriptlang.org/) (the types inference works much less in my experience, it is necessary to describe much more).

- Second, it is much more maintainable. Already because it simplifies and standardizes the React API. But above all because they allow (and enforce) to extract the stateful logic of the component in small functions easier to test, to reuse, to isolate (in case of side effects) and to understand ... Everyone remembers what hell was React patern designs such as the "[Higher-Order Components](https://reactjs.org/docs/higher-order-components.html)" 🤢

- Finally, the future. Class components (hard to read not only for humans, but for machines as well) had many technical limitations for code optimization, hot module replacement use, and static typing... which motivated the [React](https://reactjs.org/) team to create hooks and function components that allow you to do everything possible with class components and more. If, in order to support the legacy code, classes will still be supported, it seems clear since 2018 that [React](https://reactjs.org/) & Facebook is pushing for the conversion to function components. Starting today a project in class components is therefore taking the risk of a technical debt in the near future, especially since nothing says that all future new features of hooks will have an equivalent in classes...

For all this reasons, I disagree with the project instructions that make the choice of class components. To compare, main branch is in functions and a separate branch translates the main components into classes. You can see it on the [dedicated pull request](https://github.com/GoulvenC/GoulvenClech_11_02082021/pull/1) !
