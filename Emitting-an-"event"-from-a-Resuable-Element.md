After struggling a lot trying to inform the page when something happens inside a reusable component, I came up with this simple method.

In your reusable element add a boolean value to State. For example **SaveClicked**
When an event happens you want to emit, set this value to true.

![image](https://user-images.githubusercontent.com/11378702/178042156-943080da-247e-4c04-a57e-efa417a705a5.png)

If there is data associated with the event, add that to State as well.

Also add an Resuable component Custom Event that the page can call to tell the component the event has been handled.
![image](https://user-images.githubusercontent.com/11378702/178042864-83b01475-af97-4d4d-8edd-ddea3938f158.png)

This workflow should clear the event boolean, and possibly reset other data related to the event.

