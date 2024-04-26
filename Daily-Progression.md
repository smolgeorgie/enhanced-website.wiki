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
            <input type="checkbox" id="menu-toggle" style="display: none;">
            <label for="menu-toggle" class="menu-icon"
                onclick="document.getElementById('menu-toggle').click()">&#9776;</label>
            <ul class="menu">
                <li><a href="#">Home</a></li>
                <li><a href="#">Skills</a></li>
                <li><a href="#">Projects</a></li>
                <li><a href="#">Connect</a></li>
            </ul>
        </nav>
```















