## CSS selectors
<img width="967" alt="Screenshot 2022-05-10 at 4 29 23 PM" src="https://user-images.githubusercontent.com/33754197/167613877-00186976-d98c-441d-b311-a0054ca28c93.png">

## Different ways of adding style
1. External css : 
```
<head>
<link rel="stylesheet" href="mystyle.css">
</head>
```
2. Internal style:
```
<head>
<style>
body {
  background-color: linen;
}
</style>
</head>
```
3. Inline css
```
<p style="color:red;">This is a paragraph.</p>
```
All the styles in a page will "cascade" into a new "virtual" style sheet by the following rules, where number one has the highest priority:
* Inline style (inside an HTML element)
* External and internal style sheets (in the head section)
* Browser default

## CSS Color
* Text color: `<h1 style="color:Tomato;">Hello World</h1>`
* Background color: `<p style="background-color:Tomato;">Lorem ipsum...</p>`
* Border color: `<h1 style="border:2px solid Tomato;">Hello World</h1>`

## Background
* Set a background image: `background-image: url("paper.gif");`
* Repeat the background image: `background-repeat: repeat-x;`
* Position of background image: `background-position:right top`
* The background image should scroll or be fixed (will not scroll with the rest of the page): `background-attachment: fixed;`

## Borders
* Define kind of border to display: `p.dotted {border-style: dotted;}`
* Width of border: `border-width: 5px;`
* Color of border: `border-color: red;`
* shorthand property: `border: 5px solid red;`
* Rounded border: `border-radius: 5px;`

## CSS Box model
* The actual width/height of an element = Width of the element + Padding + border  
<img width="995" alt="Screenshot 2022-05-10 at 7 46 33 PM" src="https://user-images.githubusercontent.com/33754197/167650277-9f7a2652-bbbe-4f07-8c63-6afff357aa60.png">

### Margin
- The CSS margin properties are used to create space around elements, outside of any defined borders.
```
p {
  margin: 25px;
}
```
- `margin:auto`: You can set the margin property to auto to horizontally center the element within its container.
- `margin:inherit`: Inherit margin from parent.

### Padding
- `padding: 25px` : Adds top, left, right and bottom padding of 25px.

## height, width, max-height, max-width
- The max-height/width property in CSS is used to set the maximum height of a specified element. max-height/width overrides height, but min-height/width always overrides max-height/width.
- The CSS min-height/min-width property is used to prevent the CSS height/width from becoming smaller than the value specified in the CSS min-height/width property.
- The css max-height/max-width property is used to prevent the CSS height/width from becoming larger than the value specified in the CSS max-height/width property.

## Outline
- An outline is a line that is drawn around elements, OUTSIDE the borders, to make the element "stand out".

## Text
- `text-align` : Set the horizontal alignment of a text (center, left, right, justify)
- `text-decoration: underline red double 5px`: Set the text decoration properties.
- `text-transform: uppercase/lowecase/capitalize' : Change casing of text.


