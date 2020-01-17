## BEM 

At Factor1 we use BEM naming conventions to handle class names wherever we can. Done well, it makes for streamlined SCSS styles that compile nicely.

Read up on BEM [here](http://getbem.com/naming/).

[code snippets]


## Background Videos

We do not use iframes as background videos, ever, due to issues they can cause. For background videos, use an ACF File field (be sure to restrict the file type to .mp4 files).

[Screenshot of ACF]

[code snippets]


## Custom admins 

We include a customized admin for every site we build. It doesn’t have to be anything super fancy, but including brand colors and their logo is a nice touch.

Below is a snippet that you can customize as needed. This snippet we generally include in `inc/tweaks.php`:

[code snippet]


## WYSIWYG Typography Classes 

For sites that have some custom typography classes, it’s a good idea to add them as options in the WYSIWYG editors. You can even add Prelude’s `flex-video` class as an option.

`inc/tweaks.php` is a good home for this snippet.

[code snippet]

It’s also a good idea to include a stylesheet to handle the classes’ appearance in the WYSIWYG editors. You don’t need to load the fonts necessarily, and we avoid using white as a text color in the editors, but some visual indication is helpful for clients:

[code snippet]


## iPhoneX Styles

We have developed a streamlined set of snippets to handle the notch with iPhone X phones, based on this article from [CSS Tricks](https://css-tricks.com/the-notch-and-css/).

Enable in `header.php`:

[header snippet]

Add this snippet as a mixin in `assets/scss/mixins/_sugar.scss`

[mixin snippet]

To use this, make sure there is a containing element around `.container` elements. This outer element will hold any section background images, colors, etc. and gets the mixin applied to it, which will stretch those to the edges of the screen.

[code snippets]

[Browserstack screenshot]


## Footer Site Credit

Unless told otherwise, always include “Site by factor1” in the footer.

[code snippets]

