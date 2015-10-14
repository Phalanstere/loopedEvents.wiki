Welcome to the loopedEvents wiki!

Looped Events now supports the **Raphael Library**
You will find the necessary command as templates (and may use them without knowing about all the libraries dertails), but for the sake of a complete documentation they will be listed her.

To create a paper you trigger the following command:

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