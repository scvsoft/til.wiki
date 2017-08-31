# Create React App o  Como aprendi a dejar de preocuparme y amar la bomba

#### Instalando
```bash
npm install -g create-react-app

create-react-app my-app
cd my-app/
npm start
```

#### Estructura basica
```
 my-app
 ├── README.md
 ├── node_modules
 ├── package.json
 ├── .gitignore
 ├── public
 │   └── favicon.ico
 │   └── index.html
 │   └── manifest.json
 └── src
     └── App.css
     └── App.js
     └── App.test.js
     └── index.css
     └── index.js
     └── logo.svg
     └── registerServiceWorker.js
```


#### Version de javascript y magias varias soportadas
CRA Soporta ES6 con los siguientes agregados:
* [Exponentiation Operator](https://github.com/rwaldron/exponentiation-operator) (ES2016).
* [Async/await](https://github.com/tc39/ecmascript-asyncawait) (ES2017).
* [Object Rest/Spread Properties](https://github.com/sebmarkbage/ecmascript-rest-spread) (stage 3 proposal).
* [Dynamic import()](https://github.com/tc39/proposal-dynamic-import) (stage 3 proposal)
* [Class Fields and Static Properties](https://github.com/tc39/proposal-class-public-fields) (stage 2 proposal).
* [JSX](https://facebook.github.io/react/docs/introducing-jsx.html) and [Flow](https://flowtype.org/) syntax.


#### CSS, LESS, SASS? Agregando un preprocesador de CSS

Por defecto lo unico que hace con el css es pasarlo por Autoprefixer

##### Agregando SASS

```sh
npm install --save node-sass-chokidar
```

en `package.json`:

```diff
   "scripts": {
+    "build-css": "node-sass-chokidar src/ -o src/",
+    "watch-css": "npm run build-css && node-sass-chokidar src/ -o src/ --watch --recursive",
     "start": "react-scripts start",
     "build": "react-scripts build",
     "test": "react-scripts test --env=jsdom",
```

>Now you can rename `src/App.css` to `src/App.scss` and run `npm run watch-css`. The watcher will find every Sass file in `src` subdirectories, and create a corresponding CSS file next to it, in our case overwriting `src/App.css`. Since `src/App.js` still imports `src/App.css`, the styles become a part of your application. You can now edit `src/App.scss`, and `src/App.css` will be regenerated.
To share variables between Sass files, you can use Sass imports. For example, `src/App.scss` and other component style files could include `@import "./shared.scss";` with variable definitions.
>
>To enable importing files without using relative paths, you can add the  `--include-path` option to the command in `package.json`.
>
>```
>"build-css": "node-sass-chokidar --include-path ./src --include-path ./node_modules src/ -o src/",
>"watch-css": "npm run build-css && node-sass-chokidar --include-path ./src --include-path ./node_modules src/ -o src/ --watch --recursive",
>```

>At this point you might want to remove all CSS files from the source control, and add `src/**/*.css` to your `.gitignore` file. It is generally a good practice to keep the build products outside of the source control.
>
>As a final step, you may find it convenient to run `watch-css` automatically with `npm start`, and run `build-css` as a part of `npm run build`. You can use the `&&` operator to execute two scripts sequentially. However, there is no cross-platform way to run two scripts in parallel, so we will install a package for this:
>
>```sh
>npm install --save npm-run-all
>```

>Then we can change `start` and `build` scripts to include the CSS preprocessor commands:
>
>```diff
>   "scripts": {
>     "build-css": "node-sass-chokidar src/ -o src/",
>     "watch-css": "npm run build-css && node-sass-chokidar src/ -o src/ --watch --recursive",
>-    "start": "react-scripts start",
>-    "build": "react-scripts build",
>+    "start-js": "react-scripts start",
>+    "start": "npm-run-all -p watch-css start-js",
>+    "build": "npm run build-css && react-scripts build",
>     "test": "react-scripts test --env=jsdom",
>     "eject": "react-scripts eject"
>   }
>```

>Now running `npm start` and `npm run build` also builds Sass files.