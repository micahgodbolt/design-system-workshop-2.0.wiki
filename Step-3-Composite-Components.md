The great thing about making small, unopinionated, reusable components is that you can start to combine them together to make larger, more capable, slightly opinionated, reusable components. 

## Why Create Composites

Why don't we just stick with primitive controls and never worry about combining them together? Anything we create here could be created by the application dev using primitives, just like we are. Here are a few reasons:

1. Many controls that you might consider primitives are actually composite controls. A dropdown is a button that opens up a list of buttons. 
2. Many different developers will implement a composite control in many different ways. Having a consistent UI from page to page, from app to app, is incredibly important.
3. Good composite controls are full of best practices, great accessibility, and optimized performance. 
4. Sometimes you need an "opinion" about how a given UI should look or work. That's part of the design system.

## Creating A Composite

