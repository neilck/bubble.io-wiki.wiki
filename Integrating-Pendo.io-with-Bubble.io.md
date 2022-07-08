[Pendo](https://www.pendo.io/) is a tool for tracking user behavior within an app. Like Google Analytics, it lets you track page views, but you can also track individual element clicks (aka Features) without writing additional code.

# Pendo Installation on Bubble.io
Pendo requires inserting a [Javascript snippet](https://support.pendo.io/hc/en-us/articles/360046272771-Developer-s-Guide-To-Installing-the-Pendo-Snippet) and then calling the initializer onto every page you want to add tracking.

In Bubble.io, I combined both together and stored an HTML Element inside of a reusable Reusable Element. I then added the Reusable Element into to Header Reusable Element for all my pages. 

I did this so I could use the "Insert Dynamic Data" option directly within the HTML Element editor, to populate the initializer with Current User information.

## HTML Element - Appearance

### Version 1 - No Dynamic Insert
In the first version, I just set the the visitor id to the DOM element window.bubble_session_uid (no Bubble Dynamic Insert).
If you cut and paste this, remember to replace <API Key> with your Pendo API key.
Note, you can check if everything is wired up correctly by going to a Bubble.io page, and calling pendo.validateInstall() in Chrome, Developer Tools, Console. See Verifying Your Install section in [Developer's Guide to Installing the Pendo Snippet](https://support.pendo.io/hc/en-us/articles/360046272771-Developer-s-Guide-To-Installing-the-Pendo-Snippet) for more details.

![image](https://user-images.githubusercontent.com/11378702/178038573-d8d55c99-816f-498b-8648-c744273c3546.png)

`<script>`
`(function(apiKey){`
    `(function(p,e,n,d,o){var v,w,x,y,z;o=p[d]=p[d]||{};o._q=o._q||[];`
    `v=['initialize','identify','updateOptions','pageLoad','track'];for(w=0,x=v.length;w<x;++w)(function(m){`
        `o[m]=o[m]||function(){o._q[m===v[0]?'unshift':'push']([m].concat([].slice.call(arguments,0)));};})(v[w]);`
        `y=e.createElement(n);y.async=!0;y.src='https://cdn.pendo.io/agent/static/'+apiKey+'/pendo.js';`
        `z=e.getElementsByTagName(n)[0];z.parentNode.insertBefore(y,z);})(window,document,'script','pendo');`

        `// Call this whenever information about your visitors becomes available`
        `// Please use Strings, Numbers, or Bools for value types.`
        `pendo.initialize({`
            `visitor: {`
                `id:              window.bubble_session_uid   // Required if user is logged in`
                `// email:        // Recommended if using Pendo Feedback, or NPS Email`
                `// full_name:    // Recommended if using Pendo Feedback`
                `// role:         // Optional`

                `// You can add any additional visitor level key-values here,`
                `// as long as it's not one of the above reserved names.`
            `}`
        `});`
`})('<API Key>');`
`</script>`

### Version 2 - Dynamic Insert of Current User
In this version, I replaced the session id with the Current User's Unique Id and email to the Current User's Email 

![image](https://user-images.githubusercontent.com/11378702/178038109-b7da71b8-4173-4bf2-9d98-f98cb6f2d5a4.png)

Notes
* Every visitor get as Current User's Unqiue Id value, even if they don't log in. 
* you have to add single commaa around any value you are inserting using Dynamic Insert.

## Adding ID attributes for Tagging Features
When you want to track clicks on particular elements (called Features in Pendo), for stability I recommend you tag by an ID attribute added to an element for this purpose, versus Pendo trying to identity elements based on other attributes (like text). 

### Enable ID attributes in Bubble.io
This has to be enabled first under App Settings - Expose the option to add an ID attribute to HTML Elements

![image](https://user-images.githubusercontent.com/11378702/178039407-b85398b4-c08b-4efa-adb2-1d40de0f98e5.png)

### Add ID attribute to target element
Once enabled, you can set an ID attribute for an element you want to target as a feature in Pendo
It's at the very bottom of Appearance tab when viewing an element's properties.

![image](https://user-images.githubusercontent.com/11378702/178039768-935c985d-7e3e-4cbc-bdbe-59aa3f3e8fc4.png)

### Tagging in Pendo
Use the ID attribute when tagging a feature in Pendo

![image](https://user-images.githubusercontent.com/11378702/178040052-6bae4833-c33f-4d40-b075-d1b42177436d.png)


