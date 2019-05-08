## Intro

The following Web Performance Audit was done using **Chrome’s Developer Tools**, with the two main tools being the *Network* and *Audit* tabs. 

By performing this audit we will be able to measure the progress of the newest version of our app against the old, as well as how our app compares to the competition, and gain some valuable insight into what we can avoid in the future, as we scale our product up.

## The Competitor
*TodoListMe.net*

### Overview
Looking at the overall audit results for the competitor, we can see that their *Performance* score is fairly poor. The other main categories are also quite low, the most concerning being *Accessibility*. We will look at each of these areas individually and see what is causing this, and what potential things to avoid with our own app.

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/1_Comp_overall.png" width="500">

The initial thing to note here, is that **First Meaningful Paint** does not occur until 3.0s into the load. Also that **Time to Interactive** does not occur until 6.8s, and **Estimated Input Latency** taking 140ms. This is asking a lot of users, who have short attention spans and may very well leave the site before using its functionality. There are some simple things that can be addressed to correct some of these issues.

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/2_Comp_perf.png" width="500">


### Performance

* **Texture.png** is a background image that takes 269ms to download and is barely visible. A good alternative would be to use CSS to add some interest to the background.
* **Google Ads** that take 48ms each to load are called via script tags that appear midway in the HTML file. Moving these scripts to the end of the HTML file and giving them an async attribute would allow the  entire site to load prior to the ads.
* **Code-splitting** could be considered as well for both JS and CSS files. Separate the initial view and functionality into files that load immediately, moving the remainder into separate files that load asynchronously.
* **Public caching** could be used, by setting all images, icons and favicons headers to allow for public caching and also serve them in next-gen formats.
* **Minifying** the code prior to uploading to the server would make the download speed faster.

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/3_Comp_perf_opps.png" width="500">

### Accessibility

* Ensure that all images have appropriate **alt tags**.
* Make sure that the **colour contrast** has a good ratio for those with weaker eyesight or colour blindness
* Add a **lang attribute** to the HTML page for screen readers

### SEO
* Add a meta tag with **viewport** to the HTML head
* Add a meta tag with **keyword descriptions** to the HTML head

### Best Practices
* Remove **console.log errors**
* Do not use **document.write()**
* As users may create logins and enter personal information, ensure that **HTTPS** is used to serve the website
* Update the **JQuery version** being used to address security risks

## Todo App
*Original Version*

### Overview

Looking at the audit scores of our app, we can see that our *Performance* score is quite high, but that the remaining three categories could use some work. 

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/1_Orig_Overall.png" width="500">

Our **First Meaningful Paint** occurs at 1.7s, which is nicely under the recommended 2s guideline for current UX standards. **Time To Interactive** also comes in at 1.7s. And our **Estimated Input Latency** is only 10ms, which is quite short when compared with our competitor app. This is due in part to the fact that our app has much less functionality at this time however.

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/2_Orig_Perf.png" width="500">

Let’s make some improvements where we can, and perform another audit.

## Todo App
*Updated Version*

### Overview
After making some improvements, we can see that our scores have greatly increased. We have near perfect scores in all categories. Let’s look at what was done to improve our app’s performance, and what we can keep in mind for the future as we scale up.

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/1_UpdatedApp_overall.png" width="500">

### Performance

* **Render-blocking** resources are not an issue here. There is an estimated savings of 0.3ms to be gained. However this is something to keep an eye on as our app scales upwards. Future functionality could be split into separate JS files that load asynchronously.
* Images representing checkboxes were dynamically generated from a remote API. They have been replaced with **small local files** which cache and are also more visible.
* A **404** missing file called `learn.json` is no longer in existence and as such the AJAX call was removed.
* All **console.log errors** were removed.

### Accessibility
* The **colour contrast** of the title, placeholder and footer text was improved for better visibility.
* **Larger texts** have implemented for better readability.
* **User instructions** have been provided at the top of the app so that users can access all functionality.
* All icons have been made bolder and darker for **better visibility**.
* **ARIA labels** have been added to form elements for screen readers.

### SEO
* Meta tag with **site description** added.
* Meta tag with **OG descriptions** added for social networks.
* Meta tag with **viewport** specs has been added.


### Best Practices
* A **favicon** has been created.
* The code has been tidied with easy to understand **comments** added.
* An **error** that resulted in IDs not being unique has been corrected.

## Summary

After making some improvements to the original version of our app, the Web Performance Audit returns an excellent score. While we can now comfortably deploy our updated app knowing that the user experience should be quite smooth, there are still some points to **keep in mind as we scale up in the future**:

•	Keep all images small and serve them locally.
•	Ensure that all scripts load in a logical order.
•	When possible, split code and only load what is necessary in the initial render.
•	Keep colour contrast on fonts high, and font size large.
•	Minify large code before deployment.
•	Keep up with current accessibility standards to include all users.


***

*All tests have been performed in a 3G throttled Desktop environment*