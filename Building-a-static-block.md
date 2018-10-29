# Static Blocks (Gutenblock)
Static blocks are the "bare minimum" type of block, Gutenberg is capable of outputting. Content and styling don't change unless you make a purpose of programmatically changing it.

## Why: Static Blocks
The only use case I think of for static blocks is to add data/markup to the page that will never change. Maybe some kind of tracking script or pixel. A static block would simply allow you to have a "template" which you could drop anywhere.

## How: Static Blocks
The WP-CLI outputs a static block for us to tinker with already. Locally, navigate to `wp-content/plugins/wordcamp-gutenberg/blocks/gutenblock/block.js`

Heres a walkthrough of what's happening:

1) We set up a couple of variables which are used mainly for functions that are pertinent to Gutenberg.
2) We call registerBlockType - this function takes 2 parameters: `the-name/of-your-block` and an `object`
3) The name of your block should be namespaced: `namespace/name-of-block`
4) Next, we define a couple of object properties:
5) `title` - The name that should appear under the block in the Editor
6) `icon` - this is a Dashicon, note that you dont need to inclue `dashicon-` - you just need to include the name of the icon itself, for example `dashicon-tickets` becomes `tickets`
7) `category` - under what block category is this block under? We're using `widgets` - all available category names are available in the Gutenberg Block API docs
8) `supports: { html: false }` - tells Gutenberg that we should not allow users to edit the HTML structure of this block.
9) `edit` - Gutenberg blocks have two required functions. `edit` is used to manage how the editor behaves.
10) `save` - Is used to output saved content, based on editor state to the client-facing side of your site.

### Edit
In the edit function we pass `props` as a parameter. In Gutenberg, `props` is an object that contains a lot of configuration "properties", in our case, `className`. Later we'll see how we can use props in a more dynamic way.

All the edit function does is return a function called `el()` - el is a simple obfuscation of `wp.element.createElement`.

`el()` takes 3 parameters:
1) An element to create or otherwise known as a type
2) An object, more commonly known as props. We can use this for adding a className for instance.
3) The children nodes of the element, or in our case the text content we want to appear nested within the element

If we were using Babel, we could use JSX in a far more semantic way that we are doing above, but we're keeping it simple for today!

### Save
Then comes the `save()` function. Save is going to output our block on the front-end. At this point we can either:
1) `return null` and let PHP handle the output
2) Use Javascript do the work

In our case, Javascript is doing the work. You'll notice that the save function is almost identical to the edit function. We're using `el()` telling it what element to use, we have an empty attributes parameter and the child nodes/text it should output. Are you wondering about the empty attributes object in `save`? Well, unless we have a custom attribute, our className value will be applied in `save`, but it doesnt get applied in `edit` unless we tell it to. It would be good to note that this is the case specifically for `className`.

- You should never return a string in `save` - it will get escaped
- The save function actually saves content in a special way, directly into `post_content`

### Validation

Blocks are validated on initialization and save. You must be careful when creating blocks that there is no difference in markup between the `edit` and the `save` function, otherwise, you will get a scary validation message and things will break. Be careful when writing your `edit` and `save` functions in order to avoid this.
