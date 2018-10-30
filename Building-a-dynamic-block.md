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

