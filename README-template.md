# Frontend Mentor - Clipboard landing page solution

This is a solution to the [Clipboard landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/clipboard-landing-page-5cc9bccd6c4c91111378ecb9). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [source code on github](https://github.com/a-adsal/Clipboard-site)
- Live Site URL: [live view](https://a-adsal.github.io/Clipboard-site)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

- deep understainding of container querys.
- I got much more comfortable to use a bit more advanced css selector tecnueqes.
- I build my first responsive navigation bar and it was much easier than expected (you can access it on the "navbar" brach of the project). 

I am proud of this component card layout, it is adapt depened on what type of content it have and based on the size of the parent container.
it flexible becouse the ```csscontainer-type:inline-size``` will be added to the parent from the chield item wich make things much more transformable and adabptble in other projects.

```css
.features__content-wrapper {
  display: grid;
  justify-content: center;
  gap: var(--gap-l);
  div:has(> &) {
    container-type: inline-size;
    container-name: features-content__wrapper;
  }
  @container features-content__wrapper (width >= 50rem) {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

.features__img-wrapper {
  max-inline-size: clamp(18rem, calc(33.0516vw + 10.2535rem), 40rem);
}

.features__list {
  display: grid;
  justify-content: center;
  gap: var(--gap-s);
  div:has(> &) {
    container-type: inline-size;
  }
  @container (width >=52rem) {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
.features__card-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  max-inline-size: 35ch;
  gap: calc(var(--gap-s) / 2);
  > figure {
    order: -1;
  }
  @container features-content__wrapper (width >= 50rem) {
    &:not(:has(> figure)) {
      text-align: left;
      align-items: start;
      max-inline-size: 45ch;
    }
  }
}
```

### Continued development
- More readable CSS (clean code, better ways to refine it).
- Having a better approach to a "component workflow" suitable for web development.

### Useful resources

- [Container Queries, by Kevin Geary](https://www.youtube.com/watch?v=yim57ZtS_IU&list=PLBpy-YllkBayfAi3Hc7VfAI2pqQN6Aj3Q&index=49&pp=iAQB) - I don't think there is a better video to handle this subject for a beginner.
- [CSS Popover + Anchor Positioning is Magical, by Kevin Powell](https://www.youtube.com/watch?v=DNXEORSk4GU) - This helped handle mobile sidebar navigation without JS (it is avilable in the navbar branch).

### AI Collaboration

- Some Q&As about browser support for the popover attribute.


## Author

- github - [a-adsal](https://www.github.com/a-adsal)
- Frontend Mentor - [@a-adsal](https://www.frontendmentor.io/profile/a-adsal)


**Note: Delete this note and add/remove/edit lines above based on what links you'd like to share.**

## Acknowledgments

This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.

**Note: Delete this note and edit this section's content as necessary. If you completed this challenge by yourself, feel free to delete this section entirely.**
