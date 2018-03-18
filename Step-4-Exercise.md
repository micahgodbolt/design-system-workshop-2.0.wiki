### The Template

Now that we have a List component, we can start using it in our application to render out all of our Todos. Let's have you jump in and do the implementation.

1. Add a `<my-list>` component inside of the `<main>` tag.
2. Pass the todos in as the data prop.
3. Add a `<template>` tag inside of the "my-list" with slot of "item" (this matches the "name" of the slot we just made)
4. Set the `slot-scope` prop to `{item}`. We could also set it to simply `props` and then access the item as `props.item`. 
5. Add the TodoItem inside the `<template>` and pass the `item` in as the `todo` prop
6. TodoItem has two emits, `doneEdit` and `removeTodo`. Set those to their matching methods.

<my-list :data="todos">
          <template slot="item" slot-scope='{item}'>