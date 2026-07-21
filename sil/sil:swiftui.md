[TOC]

---

# unorganized thoughts

the following will just represent some of the nuance things ive learned about trying to develop an ipad/mobile browser using swiftui and uikit.

## views

i've come to learn all of the elements (at least the visual elements) adhere to a specific type called a view. so buttons, hstack, vstack, etc. all conform to this specific type. i don't exactly know what is required for the type but from messing around trying to build some components it appears it may need a makeuiview and an updateuiview.

## capturing keyboard inputs

not as simple as you might think. the issue, especially on ipad, there ins't a direct just capture this input and spit it out to the console log function or library. it requires creating an instance of a uiviewrepresentable and then implementing a ui view. most of the common building blocks are in the swiftui library. in order to capture input, you are required to use another older framework called uikit. understanding the difference between a uiview and view gives us the insight we need in order to implement the goal.

### uiview vs view

definitions below were ai generated from some of the questions i was asking regarding these components. thought they explained it better than i could.

- Swiftui views (structs): these are "blueprints." They are created and destroyed thousands of times a second. they have no "life"—they just describe what should be on screen right now.
- uikitview (classes): these are "objects." they are created once, stay in memory, and have a continuous lifecycle.

you can't directly render a uikit view within a view, you need a translation layer in the middle, a uiviewrepresentable this tells the view how to initially create and how to update the uikit. swiftui doesn't have a native way to capture keyboard input globally which is why we use uiview which has a onpressed function that we can use to listen for global shortcuts.

### putting it together

in my use case, i was running through a quick demo where i wanted cmd + \ to toggle a floating sidebar. therefore using a view (swiftui) i created a toggle variable and passed its toggle function to the representable which was then passed down to the uiview that would toggle it in the onpressed function if the right set of keys were pressed. there is slightly more setup but for the most part that is the gist of what needed to be done.

## arguments & functions

i've only inencountered two types of variables in swift so far, variables for data values (booleans, ints, etc) and functions (closures). when passing the first kind it is generally straightfoward, you pass the value with the variable name in ()s. when passing a closure and it happens the be the final element you can omit the () and just wrap it in {}.

> data type -> *functionname* (variablename: value)
> function -> *functionname* { function }
> same as
> function -> *functionname* ( variablename: { function } )

