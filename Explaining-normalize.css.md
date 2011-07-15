## HTML5 element display

### article, ...section {}

* `display: block;` : Corrects block display not defined in IE6/7/8/9 & FF3

### audio[controls], canvas, video {}

* The `audio[controls]` selector is used to avoid overriding the modern browser User Agent style `audio:not([controls]) {display:none;}` that prevents `audio` elements without controls from being displayed.

* `display: inline-block;` : Corrects inline-block display not defined in Firefox < 3.5

* `*display: inline; *zoom: 1;` : Corrects inline-block display not defined in IE7/8/9


## Base

### html {}

* `font-size: 100%;` : Corrects text resizing oddly in IE6/7 when body font-size is set using em units

* `overflow-y: scroll;` : Forces the display of a vertical scrollbar even on pages which are smaller than the viewport height. IE displays a vertical scrollbar irrespective of viewport height and this ensures that it also appears in non-IE. Doing this prevents what appears to be a horizontal shift of page content when a scrollbar appears on longer pages.

* `-webkit-tap-highlight-color: rgba(0,0,0,0);` : Removes Android and iOS tap highlight color to prevent entire container being highlighted. Uses `rgba` because Android doesn't work with `transparent`

* `-webkit-text-size-adjust: 100%;` : Prevents iOS text size adjust after orientation change, without disabling user zoom

* `-ms-text-size-adjust: 100%;` :

### body {}

* `margin: 0;` : Removes margin in all browsers and addresses margins handled incorrectly in IE6/7

### body, button, input, select, textarea {}

* `font-family: sans-serif;` : Addresses font-family inconsistency between 'textarea' and other form elements.


## Links

### a {}

* `color: #00e;` : Apply modern default link color to IE6/7

### a:visited {}

* `color: #551a8b;` : Apply modern default visited link color to IE6/7

### a:focus {}

* `outline: thin dotted;` : WebKit on OSX uses a focus halo of a fixed color (usually blue). Chrome on Windows uses an orange outline. Neither of these outlines change with link or background color and people frequently look to remove it with `:focus {outline:0;}`. They are also different from the focus outline used by other browsers on Windows or OSX. To improve consistency and avoid either having: a fixed focus style that can clash quite badly or be nearly invisible in certain designs; or removing an important accessibility aide, the outline is normalized to thin and dotted with no fixed color.

### a:hover, a:active {}

* `outline: 0;` : Improves readability when focused and also mouse hovered in all browsers. people.opera.com/patrickl/experiments/keyboard/test


## Typography

### abbr[title] {}

* `border-bottom: 1px dotted;` : Addresses styling not present in IE7/8/9, S5, Chrome

### b, strong {}

* `font-weight: bold;` : Addresses style set to 'bolder' in FF3/4, S4/5, Chrome

### blockquote {}

* `margin: 1em 40px;` : 

### dfn {}

* `font-style: italic;` : Addresses styling not present in S5, Chrome

### mark {}

* `background: #ff0; color: #000;` : Addresses styling not present in IE6/7/8/9

### pre, code, kbd, samp {}

* `font-family: monospace, monospace;` : Allows proper font-size control en.wikipedia.org/wiki/User:Davidgothberg/Test59

* `_font-family: 'courier new', monospace;` : Improves poor text-rendering of monospace in IE6

* `font-size: 1em;` : Set font-size to be equal to ancestor's font-size

### pre {}

* `white-space: pre;` :

* `white-space: pre-wrap;` :

* `word-wrap: break-word;` :

### q {}

* `quotes: none;` : Addresses CSS quotes not supported in IE6/7

### q:before, q:after {}

* `content: "";` : 

* `content: none;` : 

### small {}

* `font-size: 75%;` : 

### sub, sup {}

Prevents sub and sup affecting line-height in all browsers gist.github.com/413930

* `font-size: 75%;` : 

* `line-height: 0;` : 

* `position: relative;` : 

* `vertical-align: baseline;` : 

### sup {}

* `top: -0.5em;` : 

### sub {}

* `bottom: -0.25em;` : 


## Lists

### ul, ol {}

* `margin: 1em 0;` : 

* `padding: 0 0 0 40px;` : 

### dd {}

* `margin: 0 0 0 40px;` : 

### nav ul, nav ol {}

* `list-style: none;` : 


## Embedded content

### img {}

* `border: 0;` : Removes border when inside 'a' element in IE6/7/8/9

* `-ms-interpolation-mode: bicubic;` : Improves image quality when scaled in IE7  code.flickr.com/blog/2008/11/12/on-ui-quality-the-little-things-client-side-image-resizing/. It is on by default in IE8 and is not implemented in IE6.
 
### svg:not(:root) {}

http://lists.w3.org/Archives/Public/public-svg-wg/2008JulSep/0339.html

* `overflow: hidden;` : Corrects overflow displayed oddly in IE9 


## Figures

### figure {}

* `margin: 0;` : Addresses margin not present in IE6/7/8/9, S5, O11


## Forms

### form {}

* `margin: 0;` : Corrects margin displayed oddly in IE6/7

### fieldset {}

* `margin: 0 2px;` : 

* `padding: 0.35em 0.625em 0.75em;` : 

### legend {}

* `border: 0;` : Corrects `color` not being inherited in IE6/7/8/9

* `*margin-left: -7px;` : Corrects alignment displayed oddly in IE6/7

### button, input, select, textarea {}

* `font-size: 100%;` : Corrects font size not being inherited in all browsers

* `margin: 0;` : Addresses margins set differently in IE6/7, F3/4, S5, Chrome

* `vertical-align: baseline;` :

* `*vertical-align: middle;` : Improves appearance in IE6/7 to more closely match baseline value position in other browsers

### button, input {}

* `line-height: normal;` : Addresses FF3/4 setting line-height using !important in the UA stylesheet

* `*overflow: visible;` : Corrects inner spacing displayed oddly in IE6/7 (problems for both IE6/7 for inputs in tables)

### table button, table input {}

* `*overflow: auto'` : IE6/7 has issues with the `*overflow: visible` fix when the elements are inside a table. The `input` elements other than those with `type` of `reset`, `button`, and `submit` will not be completely contained by table cells. This is the only solution that doesn't introduce other significant layout problems or inconsistencies with other browsers. However, it involves reverting back to displaying excess inner padding for these elements in IE6/7 when they are within `table`.

### button, input[type="button"], input[type="reset"], input[type="submit"] {}

* `cursor: pointer;` : Improves usability and consistency of cursor style between image-type 'input' and others

* `-webkit-appearance: button;` : Corrects inability to style clickable 'input' types in iOS

### input[type="checkbox"], input[type="radio"] {}

* `box-sizing: border-box;` : Addresses box sizing set to content-box in IE8/9

### input[type="search"] {}

* `-webkit-appearance: textfield;` : Addresses appearance set to searchfield in S5, Chrome. Without changing the -webkit-appearance property.

In WebKit on OSX/iOS you can't control font, padding, border, and background.

In WebKit on Windows you can't control border properly. It will apply border-width but will only show a border color (which cannot be controlled) for the outer 1px of that border. In effect, it is like introducing extra padding.
The benefits of input[type="search"] - like showing past searches, clear the text in the input, etc. - are unaffected by changing the appearance value.

* `-moz-box-sizing: content-box;` :

* `-webkit-box-sizing: content-box;` : Addresses box sizing set to border-box in S5, Chrome

* `box-sizing: content-box;` :

### input[type="search"]::-webkit-search-decoration {}

* `-webkit-appearance: none;` : Corrects inner padding displayed oddly in S5, Chrome on OSX

### button::-moz-focus-inner, input::-moz-focus-inner {}

* `border: 0; padding: 0;` : Corrects inner padding and border displayed oddly in FF3/4 www.sitepen.com/blog/2008/05/14/the-devils-in-the-details-fixing-dojos-toolbar-buttons/

### textarea {}

* `overflow: auto;` : Removes default vertical scrollbar in IE6/7/8/9

* `vertical-align: top;` : Improves readability and alignment in all browsers


## Tables

### table {}

* `border-collapse: collapse;` : 

* `border-spacing: 0;` : 