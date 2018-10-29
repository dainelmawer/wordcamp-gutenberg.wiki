# Static Blocks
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
