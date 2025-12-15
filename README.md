# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### Screenshot

![](./assets/images/edge-screenshot.jpeg)

### Links

- Solution URL: [Here](https://github.com/Juanixter/recipe-page-main)
- Live Site URL: [Here](https://juanixter.github.io/recipe-page-main/)

## My process

### Built with

- HTML5
- CSS

### What I learned

I haven't used pure HTML and CSS for a while, I just wanted to refresh my knowledge and learn new things about HTML and CSS.

I did a lot of practice with different types of display options to position my HTML elements on the screen. I tried using `flex`, `inline-box`, `grid`, and the default (in most cases I think) `block`. After some tests with a bunch of `<div>` with various `<p>` inside, I decided to use mostly `flex` as my display option for positioning, it feels really similar to the "Column" and "Row" widgets from Flutter (I'm really used to using these elements for structuring the layout of apps). It just felt more natural to me, to position my layout and make it responsive (at least a little I think).

it was also my first time using "At-Rules", in this case, `@media` and `@font-face`. I used `@font-face` to use my .ttf fonts in the CSS file, and the @media to change the properties of the `<main>` element and the content inside it based on the current window width.

```css
@media (max-width: 700px) {
    main {
        min-width: 0;
        max-width: none;
        padding: 0;
        margin: 0;
    }
    main > * {
        margin: 5%;
    }
    img {
        margin: 0;
        border-radius: 0;
    }
}
 ```
```css
@font-face {
    font-family: 'Outfit';
    src: url(./assets/fonts/outfit/Outfit-VariableFont_wght.ttf);
    font-weight: 400 700;
    font-style: normal;
    font-display: swap;
}
```

Also, I just want to mention, I feel like CSS files can get really messy really fast. I suppose libraries like `React`, other frameworks or tools can truly make a difference in the readability and structure of the styling aspect of web development.

As a last mention, I tried using relative units of measure like the percentage (%), rem and em. I used '%' in some instances, mostly when I wanted to set the width of some elements to the max size of its parent element/container. I feel like it's the easiest to understand as a beginner.

### Continued development

I really enjoyed playing with the `flex` display, it felt really similar to Flutter, so I would love to use this display option in future projects. However, I also want to expand my knowledge in the different display options available, I was specially interested in `grid`, I feel like that one would be more useful to display stuff like in "Pinterest".

I would also like to explore more "At-Rules", just test what I can do with them. The `@media` at-rule was really useful (basically necessary) to make the web page behave the way it does. I checked the MDN web page to see how they use this at-rule, and I was surprised to find out how versatile this tool can be.


### Useful resources

- [MDN](https://developer.mozilla.org/en-US/) - This website is an excellent reference for detailed information about HTML, CSS and JavaScript.

## Author

- Frontend Mentor - [@Juanixter](https://www.frontendmentor.io/profile/Juanixter)
- LinkedIn - [Juan Carlos Martínez](https://www.linkedin.com/in/juan-carlos-mart%C3%ADnez-549735329/)
- GitHub - [@Juanixter](https://github.com/Juanixter)