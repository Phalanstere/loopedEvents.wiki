## Raphael

Looped Events now supports the **Raphael Library**
You will find the necessary command as templates (and may use them without knowing about all the libraries dertails), but for the sake of a complete documentation they will be listed here too.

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
        paper: "Paper",
        id: "MyCircle",
        time: 4400,
        cx: 50,
        cy: 50,
        r: 20,
        attr: { "fill": "green" } 
        };
``` 

Since you may have a multitude of paper (canvas) elements, you have to know, in which paper the element shall be drawn. Therefor the **paper** attrute - that points to the id of the paper.

The **id** property hold the id of the element, with this pointer you can remove it or assign animations to it.


Adding a rectangle  looks like this:


```javascript
 e = {
        type: "raphael",
        subtype: "add_rectangle",
        paper: "Paper",
        id: "MyRectangle",
        time: 4400,
        x: 0,
        y: 0,
        width: 100,
        height: 100,
        attr: { "fill": "green" } 
        };
``` 

### Passing events

You can also pass event functions, like this:

```javascript
 e = {
        type: "raphael",
        subtype: "add_circle",
        paper: "Paper",
        id: "MyRexctange",
        click: clickfunction,

        };
``` 

vald types:

* click
* mouseover
* mouseout
* mousedown
* mousemover



### Remove elements

To remove an element you just have to point to its id:


```javascript
  e = {
        type: "raphael",
        subtype: "remove",
        id: "MyRectangle",
        time: 9900,
        };
``` 

### Animations


```javascript
 e = {
        type: "raphael",
        subtype: "animation",
        paper: "Paper",
        id: "MyRectangle",
        time: 4900,
        duration: 900, 
        animation: { "fill": "white", "width": 12, "height": 12, "opacity": 0.5 } 

        };
``` 

An animation points to the the **id** of the element. Since you may use the same id in vaious paper contexts, it it recommendable to refer to the **paper** context too.

The **duration** says, how lon the aninmaton will be.
The **animation** property holds all the value you might know from Raphael itself.



### Arrays of events

It might be useful to bundle a list of events in one command. You can do that with the following syntax:


```javascript
  e = {
        type: "raphael",
        subtype: "sequence",
        time: 8400,
        duration: 900,
        events: [
                { type: "animate", id: "Peter", duration: 900, animation: { "fill": "purple" }  },
                { type: "animate", id: "Hans", duration: 900, animation: { fill: "yellow", width: 100, height: 100}  }
                ]
        };
``` 


The **sequence** tells the engine that it has to digest an array of events. Each single event conforms to the syntax which is listed above.
