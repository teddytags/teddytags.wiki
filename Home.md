# The TeddyTags WIKI
## What is TeddyTags??
TeddyTags is an awesome library which compiles your `fancy-named-html-elements` into valid HTML5 ones.
### Example
```html
<!-- Will be compiled as an h1 tag -->
<fancyTag>This is fancy lorem</fancyTag>
```
gets converted into
```html
<h1 id="fancyTag">This is fancy lorem</h1>
```
:crystal_ball: *Magic, right??* :crystal_ball:
## Why TeddyTags??
You might say
**We'll style up the elements with CSS and JS can do the stuff right??**
>  Hell that's a big debate. Check this [question](https://stackoverflow.com/questions/10830682/is-it-ok-to-use-unknown-html-tags) for some more information.
___

 **Shadow DOM??**

:thinking: Hmm, but see this before suggesting Shadow DOM:
> 1. You have to use a hyphen in the name of your tag. If you do, you are guaranteed to never collide with a future edition of the HTML spec. So never say `<wrong>`, always say `<quite-right>`.
> 2. You have to define a display property for your element in CSS, otherwise the rendering behaviour is undefined *(for pals using IE or absolutely dead browsers)*.
> 3. Unfortunately your custom, awesome element will be treated as a `<span>` tag. How puny!
