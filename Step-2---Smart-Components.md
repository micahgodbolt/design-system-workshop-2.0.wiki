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

Value and placeholder will be used to drive the content in the Textfield, whereas the variant will be used to specify which visual variant of the component we'll use, either `new` or `edit`. This is similar to how you might pass a class through to specify different styles, but I find this to be easier to understand, and doesn't clutter up our class name.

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
- `:data-variant="variant"` uses the same `v-bind` shorthand and sets this standard data attribute to our `variant` prop.
- `:value="value"`- the value of this input is determined by the `value` prop. This textfield is what we call a "controlled" component. 
- `@input="$emit(`input`, $event.target.value)"` - Here is our first event! On each keystroke the current value of the input ($event.target.value) is passed up to the parent as the `input` event. Emits tell the parent component that something happened in the child (a reverse callback function), and in this case we name the emit the same as the native event that triggered it.
- `@keyup.enter="$emit(`enter`)"` - Vue has special events for [several common keystrokes](https://vuejs.org/v2/guide/events.html#Key-Modifiers), so in this case we are telling any parent component that someone pressed the "enter key" while inside of this input. You'll notice that I simply name the event "enter" and not anything related to adding or editing a todo.
- `@blur="$emit(`blur`)"` - Lastly, we want to make sure that our parent components (or application) are able to respond to a blur event. Remember that the `@` is just shorthand for v-on.

