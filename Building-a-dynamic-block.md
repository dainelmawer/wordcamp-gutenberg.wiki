# Dynamic Blocks (Gutencamp)
Now its time to get a little more dynamic with our blocks. This block is a big step forward from the last block we built. So it's definitely time to put on those thinking caps. Dynamic blocks allow users to change and manipulate all sorts of settings

## Why: Dynamic Blocks
Dynamic blocks provide a way to create highly customizable experiences for content editors. With the library of React components that are available to engineers, the sky is pretty much the limit. We're going to build a rather contrived notification block that allows you to configure a few properties.

## How: Dynamic Blocks
You'll want to be working in this block `wp-content/plugins/wordcamp-gutenberg/blocks/gutencamp/block.js`

The completed block is on the branch: `feature/notification-block` - if you want to build it yourself following these instructions, just check out a new branch from `master`: `git checkout -b feature/your-branch-name`

Heres a walkthrough of what's happening:

1) Remove all the comments, this makes the file look A LOT less scary
2) We need to add way more components here, make sure you have the following added to the top of your file:

```js
	var Editable = wp.blocks.RichText;
	var AlignmentToolbar = wp.blocks.AlignmentToolbar;
	var BlockControls = wp.blocks.BlockControls;
	var InspectorControls = wp.blocks.InspectorControls;
	var ToggleControl = wp.components.ToggleControl;
	var SelectControl = wp.components.SelectControl;
```

3) You'll notice I've changed the name of the block - there's a few places you need to do this, so do a search all for `gutencamp` and replace it with whatever you want your block to be called, don't change your namespace though! All these blocks exist under one namespace!
4) Change the icon using [Dashicons](https://developer.wordpress.org/resource/dashicons)
5) Welcome to the `attributes` property. Attributes allow us to specify special properties that will help our block function in a dynamic way. They are defined as an object with sub-properties. First, we create a `content` property, each attribute takes a `type` and a `default` - there are other `attribute.properties` that you can specify, but we dont have a lot of time today! `type` tells Gutenberg what kind of data type we're handling. `default` can be used when we want to display some content to the user when they add the block for the first time. We then add two more attributes: `alignment` and `alertType`. You'll see what these do in a minute.
6) Next we're going to tackle the `edit` function. In order to access `attributes` we need to pass through `props` to the `edit` function as a parameter. `attributes` is simply just an object on `props`, so we just need to pass in the parent `props`

## Edit
1) Within the `edit` function we're going to define some variables that will help us make things a bit simpler:

```js
var content = props.attributes.content;
var alignment = props.attributes.alignment;
var focus = props.focus;
```

2) `content` you'll notice is a reference to `attributes: {content: {}}` we specified it above. Same for `alignment`. Focus is new, however, if you `console.log(props);` at this point in the `edit` function, you'll notice there are a ton of object properties that we have access to. `focus` tells us if the user has focused the cursor in our current block.
3) Right, this is where things get a little complicated, but I'm going to walk you through this.
4) First we're going to create an array called `controls`. `controls` takes a parent `el()` function.
5) Nested in the `el()` we're going to call our `InspectorControl` element, along with an empty `object` and another `el()`. It should look something like this:

```js
var controls = [
 el(
   InspectorControls,
   {},
   el()
 )
];
```

