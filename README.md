# Learning CSS Grid

### Source: 

- Coding2Go Youtube Channel: https://www.youtube.com/watch?v=S9OiWe5iBYo

### What I Learned from this video

- Use semantic tag if possible, it similar like div but it would give more context to developers. Also it would improve SEO. In this tutorial we used nav, aside, main, and footer tag.

- Core css grid attributes: 
  - `grid-template-columns`
    
    You define how many columns and its size in this attribute. You can use responsive unit (like fraction fr) or fix unit (like px). If you use fr unit, then 1 fr it will take 50% of column width. Also, if you want a column resizing based on the content, then you can use `auto`.

  - `grid-template-rows`

    You define how many rows and its size in this attribute. Similar like defining columns, you can use responsive unit, or fix unit.

  - `grid-template-areas`

    You define grid areas here. Then, you should add the `grid-area` attribute to the elemenet you wish to fill the area.


- How to make navbar, sidebar, and footer:
  - size

    In this tutorial, the size of navbar and footer are using `auto` (see the `grid-template-rows` in the style.css), so the size will depend on the content. Since there is only a few content on both navbar and footer, then we add `padding` to make it bigger. 
  - positioning

    To make footer position at the bottom of a page, we add `min-height` 100vh to the `body` (grid container). Please note, we use `min-height` here not `height` , this is to make sure if the content of html are getting too much, then the `height` will increasing and the footer would be push down to the bottom.

    To make navbar sticky to the top when user scroll down the page, we add `position` sticky and `top` 0 as distance from the top of the viewport. We implemented the same technique for the sidebar, the difference is only the `top` value, and  `align-self` start.




