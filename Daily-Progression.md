# 📆 14-04-24 Drawn sketch

For my sketch of today, I made a new design that has something familiar with a backlog or progressive dashboard. My idea was to make something that saves all SDGs and which one to work with (in progression) or SDGs that are not fitting with that certain stakeholder. You can swap between stakeholders and separate DSGs or bind them together. 

![sketch-whatsapp-small](https://github.com/smolgeorgie/enhances-website/assets/144005439/19beba78-435b-4abe-a82b-779962462e0f)


# 📆 15-04-24 Digital sketch

To work out my sketch, I used Figma to give the idea I have in mind more detail to see what it looks like. I used Mobile First so it can also be more responsive whenever I switch to desktop and tablet. 

![Figma_t6ICP49avU](https://github.com/smolgeorgie/enhances-website/assets/144005439/54e9b338-cec7-464a-9319-2a109dfdb3d5)


# 📆 17-04-24 PE Nav

My navigation bar uses CSS to create an overlapping effect, making it functional even without JavaScript. This approach prioritizes accessibility (as shown in the video) and adheres to Progressive Enhancement principles. 

* Accessibility example: Keyboard users can also navigate and reveal the menu using the "tab" key.
* Progressive Enhancement: Still functions the same without JavaScript. 

https://github.com/smolgeorgie/enhances-website/assets/144005439/7f62e55e-2b37-4a5b-a40f-4ed6660d05e8


# 📆 18-04-24 PE Nav

First base code and design on mobile first. 

![chrome_ipqx0CoC0N](https://github.com/smolgeorgie/enhanced-website/assets/144005439/2fa989bf-1f0c-4958-8c73-78c3c28e69d2)


# 📆 20-04-24 Score

I've built a scoring system for my SDG dashboard that lets users adjust their score between -5 and +5 using HTML buttons. Now I want to allow users to save these changes. To do that, I need to create a special route on my server called a POST route. This route acts like a dedicated mailbox for updates from my dashboard.  

These changes aren't permanent.  If a user refreshes the page, their score resets.  That's not ideal – I want users to be able to track their progress over time.

![chrome_lagwY4MkFa](https://github.com/smolgeorgie/enhanced-website/assets/144005439/af1bb790-52ed-4b90-8385-184a4693b7ef)



# 📆 22-04-24 Score POST route

This JavaScript code I wrote creates a special route to handle updates to a score variable I called "whatever." This route activates whenever someone sends a POST request to the main page (/) of my application.

The code acts as a listener waiting for updates from the dashboard. When a POST request arrives, it might carry data about the user's intention –  a property named "up" in the data suggests the user wants to increase the score. The code checks two things simultaneously: is there an "up" property, and is the current score less than the +5 limit I set? If both conditions are met, the code bumps up "whatever" by 1.

On the other hand, if there's no "up" property (meaning the user wants to decrease) and the current score is above the -5 limit, the code decreases "whatever" by 1. This ensures the score stays within the allowed range.

(Yes, I will change the name 'whatever', this is just the example)

```js
app.post('/', (req, res) => {
    if (req.body.up && whatever < 5) {
        whatever = whatever + 1;
    } else if (!req.body.up && whatever > -5) {
        whatever = whatever - 1;
    }
    res.redirect('/');
});
```


# 📆 23-04-24 Testing 

To test my HTML, if everything is correct and works, I pulled it through the W3 HTML validator. 
It seems I'm doing everything right :)

The stray </ main> tag is fixed. 

[Click here to see the testing results](https://github.com/smolgeorgie/enhanced-website/wiki/Testing)


# 📆 24-04-24 Nav PE 2.0


During class, the concept of Progressive Enhancement (PE) came up in relation to website design. It sparked a realization for me – my current navigation system relied on a checkbox for functionality.

While the checkbox works with JavaScript enabled, it hinders PE because it doesn't provide a basic navigation experience without scripting. To address this and ensure accessibility for all users, I've implemented changes to the navigation. Additionally, I'm incorporating a fallback navigation menu within the footer for enhanced usability, regardless of a user's technical setup.


```html
<nav>
  <div class="logo">
    <a href="index.html">Crossmar<span>X</span></a>
  </div>
  <label for="menu-toggle" class="menu-icon" onclick="toggleMenu()">&#9776;</label>
  <ul class="menu">
    <li><a href="#">Home</a></li>
    <li><a href="#">Skills</a></li>
    <li><a href="#">Projects</a></li>
    <li><a href="#">Connect</a></li>
  </ul>
</nav>
```

# 📆 08-05-24 Full week summary

## Building + testing 1

Since the navigation wasn't complete yet, I decided to shift my focus to the EJS file. This allowed me to incorporate all the SDGs and populate the filter with the appropriate data, eliminating the need for the previous hardcoded approach.

I ran through some problems, because at I first I tried working with fetch(apiUrl), creating a route that only shows the SDGs and scores from a specific stakeholders. Sadly, I couldn't make it work. Even with !!**_creating a filter route that's still hiding in my server EJS file_** as a comment :)


```js
// fetch('https://fdnd-agency.directus.app/items/hf_scores?fields=*,*.*,*.*.*&filter=%7B%22stakeholder_id%22:%221%22%7D')
//     .then(response => {
//         if (!response.ok) {
//             throw new Error('Network response was not ok');
//         }
//         return response.json();
//     })
//     .then(data => {
//         // Log all SDGs, Titles, and Scores
//         data.forEach(item => {
//             console.log('Score:', item.score);
//             console.log('SDG:', item.sdg_id.title);
//             console.log('Title:', item.sdg_id.title);
//         });
//     })
//     .catch(error => {
//         console.error('There has been a problem with your fetch operation:', error);
//     });
```

## Building + testing 2

By reusing the existing paths I had created, I was able to incorporate all the SDGs. This meant I could simply include all the SDGs and apply the same filtering logic I had previously hardcoded. This worked and put in srcset so it worked throughout all. 

**What does it do?**

The browser examines the available options and picks the image that best fits the user's screen dimensions and resolution. This ensures that users on smaller devices, like phones, don't download unnecessarily large images that would slow down their browsing experience.

```html
                                <picture class="sdg">
                                    <source
                                        srcset="https://fdnd-agency.directus.app/assets/<%= sdgs.icon %>?format=avif&eight=450&width=50"
                                        type="image/avif">
                                    <source
                                        srcset="https://fdnd-agency.directus.app/assets/<%= sdgs.icon %>?format=webp&eight=450&width=50"
                                        type="image/webp">
                                    <img src="https://fdnd-agency.directus.app/assets/<%= sdgs.icon %>"
                                        alt="<%= sdgs.title %>" class="sdgs-img">
                                </picture>
```

I had some trouble with implementing the images(sdgs) as you can see below. 

![opera_eWmAT9FALQ](https://github.com/smolgeorgie/enhanced-website/assets/144005439/9435580b-71b2-4da4-b94f-8e8ee7a02c6e)

## Sketching + building + testing

I finally got everything working as intended, only to discover my entire layout had broken!  Strangely, the add-items class somehow ended up inside the **embedded code (<% %>)**, even though it functioned correctly before. Moving it outside the embedded code didn't resolve the issue. So, my intuition said: something is wrong with, or my CSS, or my html structure. Back to the drawing board I was. 

**My sketch**

![layout scrollbar](https://github.com/smolgeorgie/enhanced-website/assets/144005439/df1bd738-425a-49a9-9ce4-508945370d1c)


Taking another look at the design with fresh eyes helped me spot the problem. My class names were all jumbled up and hard to tell apart, making my CSS a mess. With a clearer picture in mind, fixing things was easy. I found two classes that were fighting with each other, and I forgot to use the overflow setting on the right one. Problem solved!

```css
.scrollbar {
    margin: var(--content-border-margin);
    max-height: 25rem;
    overflow: auto;
}
```

![opera_GT6xRonOlZ](https://github.com/smolgeorgie/enhanced-website/assets/144005439/ec5a9bdf-fd1f-4e0e-b898-c7fa33b28ae4)


# 📆 13-04-24 UML sketches

For our dashboard design, we made an UML sketch. 

![IMG_9378](https://github.com/smolgeorgie/enhanced-website/assets/144005439/7107b092-fe79-4860-b2a3-bda3289e37c0)














