## Raphael

Looped Events now supports the **Raphael Library**
You will find the necessary command as templates (and may use them without knowing about all the libraries dertails), but for the sake of a complete documentation they will be listed her.

To create a canvas (in Raphaels terminology: a **paper**) you trigger the following command:

```javascript
e = {
        type: "raphael",
        subtype: "create_paper",
        div: "element",           // this is optional
        id: "Paper",              // the ID of the canvas element
        time: 4200,
        duration: 20, 
        width: 300,
        height: 300
        };
	
``` 
If you chose a div the repective canvas will have the size of its parent element.
In anyway, it will be identifiacle by its idea.

To remove a canvas you write:

```javascript

    e = {
        type: "raphael",
        subtype: "remove_paper",
        id: "Paper",
        time: 10900,
        };
``` 

### Adding elements

One can add a circle with the following syntax:

```javascript
 e = {
        type: "raphael",
        subtype: "add_circle",
        paper: "Papier",
        id: "Peter",
        time: 4400,
        duration: 20, 
        cx: 50,
        cy: 150,
        r: 20,
        attr: { "fill": "green" } 
        };
``` 


