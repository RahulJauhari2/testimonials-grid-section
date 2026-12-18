# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)


## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Desktop view](./captured/desktop-view.png)
![Mobile view](./captured/mobile-view.png)


### Links

- Solution URL: (https://github.com/RahulJauhari2/testimonials-grid-section)
- Live Site URL:(https://rahuljauhari2.github.io/testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned


```css
@media (min-width:1024px) {
    main {
        max-width: 1100px;
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap:1.5rem;
    
    }
    .card {
        margin: 0;
    }
    .daniel {
        grid-column-start: 1;
        grid-column-end: 3;
    
    }
    .patrick {
        grid-column-start: 2;
        grid-column-end: 4;

    }
    .kira {
         grid-column-start: 4;
         grid-row-start: 1;
         grid-row-end:3;
        
    }
    .jeanette {
       grid-column-start: 1;
       grid-row-start:2;
    
    }
}
```


### Continued development

completely comfortable with css. css grid techniques i found useful.i want to refine and perfect grid.


## Author

- Website - [Rahul jauhari](https://rahuljauhari2.github.io/social-links-profile/)
- Frontend Mentor - [@RahulJauhari2](https://www.frontendmentor.io/profile/RahulJauhari2)
- Twitter - [@Rahul_jauhari87](https://x.com/Rahul_jauhari87)


## Acknowledgments

This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.

