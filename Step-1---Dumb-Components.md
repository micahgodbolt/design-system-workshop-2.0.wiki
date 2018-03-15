Often called pure, or stateless components, a dumb component is one that you will render to the page and never think about again. 

## Creating our first component

We will be using [Yeoman](http://yeoman.io/) to scaffold out our new components. 

```bash
npm run scaffold Link 
```

This will create a `Link.vue`, and `Link.stories.js` file in a Link folder in our components folder. Straight away you'll see that Storybook is able to render the new component file.

## Looking over Link.vue

Inside of the template tags we'll add the following Vue flavored template

```
<a class="Link" :href="href"> <slot/> </a>
```

The convention we're using is to capitalize the component name anywhere that it is used (Folder, File, Class etc). Think of the components name as a proper noun. This is only a convention we're using here (one of our road runner rules). Feel free to use whatever convention works best for you in your project.

The next thing to note is the `:` before the `href`. This is the [shorthand notation](https://vuejs.org/v2/guide/syntax.html#Shorthands) for `v-bind`. This symbol signifies that the following attribute will be getting its value from a computed value, in this case the variable `href`.

Lastly the `<slot/>` element denotes the placeholder of where the child content of our Link component will be rendered. Therefore `<Link>Hello</Link>` will yield `<a class="Link">Hello</a>`. You could also pass the Link text through as a property.

```vue
<template>
  <a class="Link" :href="href"> {text} </a>
<template />
```

```vue
<Link text="Hello" />
```


