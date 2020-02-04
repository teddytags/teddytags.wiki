# The TeddyTags WIKI
# Table of Contents
* [What is TeddyTags??](#what-is-teddytags)
    + [Example](#example)
* [Why TeddyTags??](#why-teddytags)
* [How TeddyTags solves these issues](#how-teddytags-solves-these-issues)
# What is TeddyTags??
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
# Why TeddyTags??
You might say
**We'll style up the elements with CSS and JS can do the stuff right??**
>  Hell that's a big debate. Check this [question](https://stackoverflow.com/questions/10830682/is-it-ok-to-use-unknown-html-tags) for some more information.
___

 **Shadow DOM??**

:thinking: Hmm, but see this before suggesting Shadow DOM:
> 1. You have to use a hyphen in the name of your tag. If you do, you are guaranteed to never collide with a future edition of the HTML spec. So never say `<right>`, always say `<quite-right>`.
> 2. You have to define a display property for your element in CSS, otherwise the rendering behaviour is undefined *(for pals using IE or absolutely dead browsers)*.
> 3. Unfortunately your custom, awesome element will be treated as a `<span>` tag. How puny!

# How TeddyTags solves these issues
1. TeddyTags compiles your awesome elements using the [outerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/outerHTML) which doesn't need cranky rules like those of shadow DOM. So never say `<quite-right>`,
always say `<right>`.
2. Shadow DOM, since being new, can't be used on old, dead browsers like the IE. But **outerHTML is supported in old browsers, even in IE 4.**. Comparison of their support:  
[Shadow DOM](https://caniuse.com/#feat=shadowdomv1) **vs** [outerHTML](https://caniuse.com/#feat=mdn-api_element_outerhtml)
3. That's little imaginary to say, but you can even change valid HTML5 elements too. Check this [pen](https://codepen.io/obnoxiousnerd/pen/oNgKPXw) if you don't believe. So you rock, no one's here to stop you by reciting some kiddy rules :sunglasses:. 