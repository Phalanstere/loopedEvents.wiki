Looped Events supports the powerful **Greensock** library.

## Adding events:

```javascript
 var e = {
        type: "greensock",
        div: "Fenster",
        time: 100,
        desc: "Hintergrund wird rot",
        color: "red",
        duration: 1700,
        fontSize: "7em",
        left: 100,
        ease: "Sine.easeOut"
        };
	
``` 

* The **div** parameter refers to the div you want to be affected.
* **time** says when the effect shall take place
* The option **desc** is the description of the event which is visible in the editor
* The **duration** parameter determnies how lonh the animation will be.

You have the full palette of options at hand, that you have also in css. Text shadows, border, font-sizes etc. It's basically like writing css code.


Since the **-** token is not allowed in js, you have to modify these expressions.
Instead of **font-size**  you have to write **fontSize**


