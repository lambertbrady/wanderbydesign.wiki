##Questions
**Q:** Do we want style sheets for every type of page (front, about us, gallery, blog)?  
**A:**   possibly - home page and about us will definitely have separate style pages, although many of the elements from each page will overlap. It would be nice to modularize things - for example, each paragraph, no matter what type of page it's on, has a set padding, margin, etc. that can be overridden in the individual stylesheets if needed. Individual pages will probably mess more with positioning different modules than anything else. I'm not sure about gallery - we could do custom css, or add js plugins to deal with it. We'll have to see what works best.


**Q:** How much of the SA should the map include (all the way up and down? or just up to ecuador and down to patagonia?)?  
**A:**  All of the following countries: Ecuador, Peru, Bolivia, Chile, Argentina, Uruguay. I think we'll just have to scroll the page to the spot we're at. Since we're starting north in Ecuador this will be an easy thing to add later, once we get more important items figured out.


**Q:** Do we want a landing page for the blog section if you just click on blog (maybe be able to just scroll down to the full blog post list)?  
**A:**  


**Q:** Do we want a contact page with emails? I'm thinking yes  
**A:**   Yes


## Things we need to figure out
- How to best use the wp meta data instead of hard-coding things (ie. <?php bloginfo('wpurl');?>)
- html validator
- contrast checking
- site map