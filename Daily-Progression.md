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

I made a score section, where it adds up to +5 and can subtract to -5. That's also the limit I've set with JavaScript. I also used HTML buttons for this action. 

What I want: create a POST route, so the client can change the SDGs score inside the dashboard.

![chrome_lagwY4MkFa](https://github.com/smolgeorgie/enhanced-website/assets/144005439/af1bb790-52ed-4b90-8385-184a4693b7ef)



# 📆 22-04-24 Score POST route

I made sure the +5 and -5 subtraction and adding were put within the server-side JavaScript. This I do, because I want the calculation be based on the user input (the SDG score). This is set up for now, but in the end, I want a GET-route from the actual database, Directus, into my webpage, so the actual scores can be changed and edited (POST-ed).  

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
















