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
	const { RichText, AlignmentToolbar, BlockControls, InspectorControls } = wp.editor;
	const { SelectControl } = wp.components;
	const { createElement } = wp.element;
	const { registerBlockType } = wp.blocks;
	const { __ } = wp.i18n;
```

3) You'll notice I've changed the name of the block - there's a few places you need to do this, so do a search all for `gutencamp` and replace it with whatever you want your block to be called, don't change your namespace though! All these blocks exist under one namespace!
4) Change the icon using [Dashicons](https://developer.wordpress.org/resource/dashicons)

```js
attributes: {
    content: {
        type: 'string',
        default: 'Editable block content...',
    },
    alignment: {
        type: 'string',
    },
    alertType: {
        type: 'string',
    }
},
```
5) Welcome to the `attributes` property. Attributes allow us to specify special properties that will help our block function in a dynamic way. They are defined as an object with sub-properties. First, we create a `content` property, each attribute takes a `type` and a `default` - there are other `attribute.properties` that you can specify, but we dont have a lot of time today! `type` tells Gutenberg what kind of data type we're handling. `default` can be used when we want to display some content to the user when they add the block for the first time. We then add two more attributes: `alignment` and `alertType`. You'll see what these do in a minute.
6) Next we're going to tackle the `edit` function. In order to access `attributes` we need to pass through `props` to the `edit` function as a parameter. `attributes` is simply just an object on `props`, so we just need to pass in the parent `props`

## Edit

```js

edit: ( props ) => {

}
```
1) Within the `edit` function we're going to define some variables that will help us make things a bit simpler:

```js
const { content, alignment, focus } = props.attributes;
```

2) `content` you'll notice is a reference to `attributes: {content: {}}` we specified it above. Same for `alignment`. Focus is new, however, if you `console.log(props);` at this point in the `edit` function, you'll notice there are a ton of object properties that we have access to. `focus` tells us if the user has focused the cursor in our current block.
3) Right, this is where things get a little complicated, but I'm going to walk you through this.
4) First we're going to create an array called `controls`. `controls` takes a parent `createElement()` function.
5) Nested in the `createElement()` we're going to call our `InspectorControl` element, along with an empty `object` and another `createElement()`. It should look something like this:

```js
var controls = [
 createElement(
   InspectorControls,
   {},
   createElement()
 )
];
```
6) This may seem complicated but all we're really doing is creating a React element. `InspectorControls` is the element we want to create, the `{}` tells React we arent passing any attributes to the element and the last `createElement()` is the children we want to nest inside `InspectorControls`
7) Next, we're going to flesh out our nested `createElement()` - we're going to follow the same pattern here:

```js
createElement(
    SelectControl,
    {
     label: __('Change Alert Type'),
     help: __('Allows you to choose a class to style the alert'),
     onChange: ( newAlertType ) => {
	props.setAttributes({
	   alertType: newAlertType
	})
     },
     options: [
         {
           value: 'default',
           label: 'Default'
         },
         {
           value: 'success',
           label: 'Success'
         },
         {
           value: 'danger',
           label: 'Danger'
         },
         {
          value: 'warning',
          label: 'Warning'
         }
     ]
    }
)

```

8) So whats going on here now? We're telling Gutenberg to create an instance of the `SelectControl` element (creates a select) we then fill out some `attributes` for `SelectControl` among others it takes: `label`, `help` for help text to explain to the user how to use it or what it does, we then specify an `onChange` property which takes a function that we will define later. Whenever we use are `select`, this function gets called. Finally we specify some `options`, this comes in the form of an `object array`, it `object` takes a `value` and a `label` property. Is this starting to make sense? These properties will be output on an `<option></option>` element. React and Gutenberg are doing all the hard work for us.
9) Note the `onChangeSelect` - this function is defined in our `edit` function. 
10) The function takes a parameter which acts as the `new` value of `attributes` - in our `SelectControl`s case, we are updating `props.attributes.alertType` - these functions use a special method attached to `props` called `setAttributes` - it may look complex, but all we're doing is setting `props.attributes.alertType` to its updated value `newAlertType` which React passes through when the event occurs in the browser and saves it in memory.

### Return

1) We now come to the `return` part of our `edit` function. We're going to be returning an `array` of React elements. 
2) The array we're returning only has 3 elements:

```js

return [
  controls,
  createElement(),
  createElement()
];
```
3) First we add in our `controls` array. 
4) We can then flesh out the first `createElement()`: 

```js
createElement(
    BlockControls, {
     key: 'controls'
    },
    createElement(
     AlignmentToolbar, {
        value: alignment,
        onChange: ( newAlignment ) => {
	    props.setAttributes({
	        alignment: newAlignment
	    });
	}
     }
    )
)
```

5) We're telling Gutenberg to initialize `BlockControls` and the `AlignmentToolbar`, note how we're passing in `alignment` props as `value` and the `onChangeAlignment` to `onChange`.
6) Then for the final `createElement()` of our `return` statement:

```js

createElement(
    Editable, {
       tagName: 'p',
       className: props.className + ' ' + props.attributes.alertType,
       value: content,
       onChange: ( updatedContent ) => {
           props.setAttributes({
	       content: updatedContent
	   });
       },
       style: {
	  textAlign: alignment
       },
       focus: focus,
       onFocus: props.setFocus
    }
)
```
7) This `createElement()` takes `Editable` as a React element, and we pass it a ton of `attributes`. There are some things to point out here though. 
8) Note how we're passing in `props.attributes.alertType` as part of the CSS class name? This is so we can style the alerts differently depening on if they are a `sucess`, `warning` or `error`. 
9) `value` is set to our `content` variable. 
10) `onChange` yet again takes our `onChangeContent` function which ensures we have the value the user entered in the editor. 
11) We output the `text-align` css property as an inline `style=""` attribute - not that the CSS properties here use `camelCase` as we're dealing with an `object`
12) Next we simply just keep track of focus in the block so we can better align with how Gutenberg works.

That was a mammoth task, you're done with `edit`!

## Save

```js

save: ( props ) => {

}
```

Thankfully, the `save` function is a lot less complicated. 
1) For simplicity sake we cache some `attributes`:

```js
var content = props.attributes.content;
var alignment = props.attributes.alignment;
var alertType = props.attributes.alertType;
```
2) The above step is not necessary, it just makes things a bit cleaner.
3) Next we need to `return`:

```js
return createElement(
   'p', {
       className: props.className + ' ' + alertType,
       style: {
	  textAlign: alignment
       },
    },
    content
);
```
4) Here, we are returning a `<p>` tag, we are only passing in the `className` and style attributes as well as content. This means, that when Gutenberg saves the post, it captures the `alertType` as well as the `textAlign` and any content that the user has updated/changed.
