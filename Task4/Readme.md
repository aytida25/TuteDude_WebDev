# Task 4 - CSS Units, Box Model and Fonts

Open [index.html](index.html) in a browser to view the landscape and the **CLICK** button. Keep [style.css](style.css) and [landscape.jpg](landscape.jpg) in the same folder so the page works offline.

## How the layout works

- The container fills half the viewport width (`50vw`) and 80% of its height (`80vh`). Margins of `25vw` on each side and `10vh` above and below center it on the page.
- The image fills the top 80% of the container. `object-fit: cover` crops the edges as needed to preserve the image's proportions.
- The button fills the remaining 20%. It has a vertical black-to-orange gradient and pink Arial text sized at `4vmin`, which scales with the smaller viewport dimension.
- `box-sizing: border-box` includes the button's border and padding in its height so the page fits without scrolling.

The button demonstrates CSS styling only. Clicking it has no assigned action.
