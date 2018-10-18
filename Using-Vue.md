## Creating a component

```bash
$ npm run scaffold Example
$ npm start
```
## Passing values into our component

Open `Example.stories.js` and pass some props into our Example component. On line 20 add the text and testing prop. 

```vue
<!-- Example.stories.js -->
<Example text="Hello" :testing="[1,2,3]" > </Example>
```
Notice that the `testing` prop is prefixed with a colon. Vue assumes all attribute values are strings unless you prefix the attribute with `v-bind:`, or the shortcut for v-bind, `:`. This tells Vue to look at [1,2,3] as an array rather than a string of brackets, commas and numbers.

## Using props in our component

First thing we need to do is tell our component which attributes we care about. We do this by adding the attribute name string to our `props` array.

```vue
<!-- Example.vue -->
<script>
export default {
  components:{},
  props: ["text", "testing"]
};
</script>
```
Now that these props have been pulled into our component we can use the string `text` and the array `testing` in the template above.

## Using props in our template

To pass strings from our component into the HTML template we use the common convention of wrapping the variable name with brackets.

```vue
<!-- Example.vue -->
<template>
  <div>
    {{text}}
  </div>
</template>
```

We can also use our props to perform logic inside of our template

```html
<!-- Example.vue -->
<template>
  <div>
    {{text}} <span v-if="text=='Hello'"> World </span>
  </div>
</template>
```
Vue uses logic directives placed directly onto our HTML elements. If we only want to render this "World" span if the previous text is equal to "Hello", we add the `v-if` directive onto that span. If the result of that test if false the entire span will be excluded from the page.

## Looping through data

If we are given a prop that contains more than one value, we often want to iterate through all of those values. To do this we can use the `v-for` directive. Similar to `v-if` directive, we place `v-for` directly on the element we want to affect.

```vue
<!-- Example.vue -->
<template>
  <div> 
    <ul>
      <li v-for="value in testing" :key="value"> Testing {{value}} </li>
    </ul>
  </div>
</template>
``` 
This `value in items` syntax is a pretty common and means that during each loop we'll take the value from `testing` and assign it to the `value` variable. If we wanted to grab the actual key along with the value, we can do the following:

```vue
<!-- Example.vue -->
<template>
  <div> 
    <ul>
      <li v-for="(value, key) in testing" :key="key"> Testing {{value}} </li>
    </ul>
  </div>
</template>
```

## Applying styles

We often use lists for their semantic nature...not their default styles. If we want to get rid of the default list styles, we can add that css to the style tag below.

```vue
<!-- Example.vue -->
<style lang="scss" scoped>
li {
  list-style: none;
}
</style>
```

But won't that change every list in your entire application? Fortunately the answer is no! Vue ships with scoped styles right out of the box. This means that our `li` style and all of our `<li>` tags are appended with a hash unique to this component

![image](https://user-images.githubusercontent.com/1434956/47132282-f2112e00-d257-11e8-8fad-982074e76c2b.png)


## Pulling our component into our app

Open App.vue then import our Example component and add it to our "components" list.

```vue
<!-- App.vue -->
<script>
  import Example from './components/Example/Example.vue';

  export default {
    name: "app",
    components: {
      Example
    }
  }
</script>
```

Our App.vue is just another Vue component, so it has the exact same setup as our Example component. Template, Script and Style.

### Using our component
Just like we were able to use props passed into our example component, we are also able to render components passed into our App component. But this time, instead of wrapping them with brackets `{{}}`, we use them just like HTML elements.

```vue
<template>
  <div id="app">
    <Example text="Hello" :testing="[1,2,3]" />
  </div>
</template>
```

And since we aren't passing anything inside of the component, we can simply self close it and omit the closing tag.

## Up next

Now that we know the basics of Vue, lets commit this work and start talking about creating a design system!

```
$ git commit -am "Example component"
$ git checkout 01-demo
```

