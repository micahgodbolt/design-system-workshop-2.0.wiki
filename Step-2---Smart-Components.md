A smart component is one that more than simply render markup to the page. A smart component may contain internal state such as `isOpen` or `isSelected` that can be modified by interacting with the component. It may also contain event handlers that perform specified functions whenever that event occurs. This could be a response to a keystroke, click, mouseenter/leave (interactive event), or upon load, render, or update, often called non-interactive event, or lifecycle. 

## Building our First Smart Component

Once again we can rely on Yeoman to help scaffold this component:

```bash
$ npm run scaffold Textfield
```

With the new Textfield scaffolded out, we can start to update the vue file. 
 
### Script Tag

We'll start here, as the props will affect the rest of the code. 

```
props: ['value', 'placeholder', 'variant']
```

Value and placeholder will be used to drive the content in the Textfield, whereas the variant will be used to specify which visual variant of the component we'll use, either `new` or `edit`. 

### Template Tag

```html
  <input class="Textfield"
    autocomplete="off"
    :placeholder="placeholder"
    :data-variant="variant"
    :value="value"
    @input="$emit(`input`, $event.target.value)"
    @keyup.enter="$emit(`enter`)"
    @blur="$emit(`blur`)"
  >
```

This component has quite a few more attributes than our past example, so let's walk through them. 

- `autocomplete="off"` is the standard HTML property that makes sure the browser doesn't try to autocomplete previously entered values. Notice that this is the only attribute without a `:` or `@` before it. 
- `:placeholder="placeholder"`uses the shorthand for `v-bind` to set this input's placeholder value to whatever is passed into the component's `placeholder` props.
