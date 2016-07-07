https://developer.wordpress.org/themes/template-files-section/page-template-files/page-templates/

To add a custom page, go into Wordpress Admin and click "Add New." After the page is created, note the Permalink, which will look something like this:  http://dev.wanderbydesign.co/about-us/

If you click the Edit button, what you are editing is the "Slug," so the slug in the link above would be "about-us." By default, any page will get its information from the page.php file. However, we can change that.

To do so, add a file in the theme directory with the following naming convention: page-{slug}.php
In this case, that would look like this: page-about-us.php
Once that file is added, the About Us page will use our custom .php file, and we can update things from there.