Our templates will use pre-composed React Components that will take an object as props.

After building up this object, require in our library, create the React Component D3 template that you would like to use, then set the state.

Lastly, pass the built up object as props to your React D3 Library Template Component, and you're good to go.

Building Up the Object:

Depending on which template you have chosen, we will guide you through building an object that when passed to the template component, which automate many of D3's functionality.

Make a file for your object. We will refer to this object as data from now on.

`const data = {}`

All objects will have a height and width property that will describe the size of the svg element you will be rendering. You don't need to take into account margins, as there is a property for that as well.  Keep in mind that the values will represent pixels, but should be numbers,

`500` or `750`

as opposed to using a string indicating pixels.

```
data.width = 500;
data.height = 750;
```



Area Chart:

