## Creating a component

```bash
$ npm run scaffold Example
$ npm start
```
## Passing values into our component

Open `Example.stories.js` and pass some props into our Example component. On line 20 add the text and testing prop. 

```vue
<Example text="Hello" :testing="[1,2,3]" > </Example>
```
Notice that the `testing` prop is prefixed with a colon. Vue assumes all attribute values are strings unless you prefix the attribute with `v-bind:`, or the shortcut for v-bind, `:`. This tells Vue to look at [1,2,3] as an array rather than a string of brackets, commas and numbers.

## Using props in our component

First thing we need to do is tell our component which attributes we care about. We do this by adding the attribute name string to our `props` array.

```js
export default {
  components:{},
  props: ["text", "testing"]
};
```
Now that these props have been pulled into our component we can use the string `text` and the array `testing` in the template above.

## Using props in our template

To pass strings from our component into the HTML template we use the common convention of wrapping the variable name with brackets.

```html
<div>
  {{text}}
</div>
```

We can also use our props to perform logic inside of our template

```html
<div>
  {{text}} <span v-if="text=='Hello'"> World </span>
</div>
```
Vue uses logic directives placed directly onto our HTML elements. If we only want to render this "World" span if the previous text is equal to "Hello", we add the `v-if` directive onto that span. If the result of that test if false the entire span will be excluded from the page.

## Looping through data

If we are given a prop that contains more than one value, we often want to iterate through all of those values. To do this we can use the `v-for` directive. Similar to `v-if` directive, we place