# Assignment-01 REFLECTION

---

## - What did I achieve?
  1) I made sure each section of my website had their respective semantic elements. I used a ```<header>```, ```<nav>```, ```<body>```, ```<footer>```, etc...
  2) I used absolute positioning in the CSS to put text on top of images.
  3) I tried to make the layout flexible and responsive, by using CSS flexbox, but also percentages in widths (e.g. ```width: 100%;```). For some objects I had to set minimum widths and maximum widths too, to make sure the layout is visually appealing at all times. For example, for the logo, I set its width as ```width: 25%```, however I noticed that when I would decrease the screensize, the logo would then become too small to have a nice ratio with the rest of the site's structure, so that's when I decided to use ```max-width``` and ```min-width```.
  4) All my images are correctly implemented and their source paths are working.
  5) Because the images I used for the main sections of the body of my site were from the internet, they all came in different sizes. I had to make sure they all had the same width for consistency, so I had to use ```object-fit: cover``` in the CSS, so the images all fit their container (and would stretch to do so, if necessary).
  6) For the nav links and buttons I added a hover effect so the site feels more responsive to user action. For the nav links I also added a shadow effect to make it more interesting, and for the hover effect I added ```transition: 0.5s``` so that the change to a different colour on hover wouldn't be as abrupt.
  7) I added a 'Back to top' button which is always fixed at the bottom-right corner of the screen. At first, when I searched how to do it, most results said it needed JS to work. However, I eventually found a way by using only HTML, which simply makes use of ```<a>``` tags.

---

## - What wasn't I happy with?
1) The site is responsive - up to a certain point. Using the browser dev tools to test the feature, I noticed that for some phone screen sizes, the layout would get a bit messy. For example, the left-most text on the nav bar would get cut off, or the 'Back to top' button would seemingly go out of view. I am not 100% sure of why, but it's probably to do with all the elements interacting with each other in the flexbox model, and possibly margins. The layout works fine on desktop and iPad sizes, though, even when changing the window dimensions.
2) I tried implementing the 'background music playing automatically when loading the site' feature, however, after a bit of searching and reading around StackOverflow and other articles, it seems automatic background music is blocked by browsers by default. To get around that, as far as I found out, I would need to use JavaScript/JQuery? which seemed a bit too scary and complicated for me, currently. Sadly, I had to abandon that endeavour.

---

## - Conclusion
I had a lot of fun doing, and playing around with, this assignemnt. Sometimes the CSS was very frustrating as things wouldn't go where you wanted them to go, but eventually I achieved a result I was happy with. In the future I want to sort out the layout for mobile sizes, perhaps by using CSS ```@media``` queries (which I briefly saw when researching about responsive design). I also would like to add additional pages to 'complete' the site, as the nav links are there but currently don't send you anywhere. Finally, I would like to make the 'Back to top' button more effective: it appears only after you've scrolled enough for the nav bar to disappear. I think that's where JavaScript would definitely be needed.

---

## - References
1) For hover effects including shadows, I read about it on [W3Schools](https://www.w3schools.com/css/css_text_shadow.asp).
2) For responsive image sizes, I also read about it on [W3Schools](https://www.w3schools.com/css/css_rwd_images.asp).
3) For object-fit cover... Surprise! [W3Schools](https://www.w3schools.com/csS/css3_object-fit.asp) again.
4) For transition effects, I read about it on [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transition).
5) For the 'Back to top' button, I read about it on this [StackOverflow](https://stackoverflow.com/questions/32102747/how-to-make-a-back-to-top-button-using-css-and-html-only) thread.

---
