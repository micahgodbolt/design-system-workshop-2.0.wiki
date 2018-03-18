The great thing about making small, unopinionated, reusable components is that you can start to combine them together to make larger, more capable, slightly opinionated, reusable components. 

## Why Create Composites

Why don't we just stick with primitive controls and never worry about combining them together? Anything we create here could be created by the application dev using primitives, just like we are. Here are a few reasons:

1. Many controls that you might consider primitives are actually composite controls. A dropdown is a button that opens up a list of buttons. 
2. Many different developers will implement a composite control in many different ways. Having a consistent UI from page to page, from app to app, is incredibly important.
3. Good composite controls are full of best practices, great accessibility, and optimized performance. 
4. Sometimes you need an "opinion" about how a given UI should look or work. That's part of the design system.

## Creating Our TodoItem

After starting with our obligatory `$ npm run scaffold TodoItem` we can start pulling in the components that we are going to be combining. This is a pretty simple composite, but now that we've established it, we can continue to improve it over time as we add more functionality.

```
import myButton from "../Button/Button.vue";
import myTextfield from "../Textfield/Textfield.vue";

export default {
  components: {myButton, myTextfield},
  props: ['todo']
};
```

You'll notice we have a single prop being passed into this component, a singular `todo`. As I said above, this component is a bit more opinionated than our textfield, or button. We know "what" this component will be representing, and we know some of the basic actions we can take on a todo, but we will avoid any actual business logic so that this component could be used in various applications that need todo items.

### Creating An Interface

Here are things we know a Todo should be able to do.

1. Render a todo item
2. Inform the parent when new text has been entered
3. Emit an event when the enter key has been pressed
4. Indicate when focus leaves the input (blur)
5. Signal that the delete button has been pressed

Note that none of these callbacks/emits actually DO anything. They just tell the parent that something happened, and the parent can decide how to act upon that information.


So here's how the markup will look.

```vue
  <div class="TodoItem">
    <myTextfield
      :value="todo.title"
      variant="edit"
      @input="(value) => { todo.title = value }"
      @blur="$emit(`doneEdit`, todo)"
      @enter="$emit(`doneEdit`, todo)"
    />
    <myButton class="delete" @click="$emit(`removeTodo`, todo)">×</myButton>
  </div>
```




 

