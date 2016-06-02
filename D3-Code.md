**D3 Code**

In the file with your D3 code you would like to convert into a react component, first create a node for D3 to work with. Then where ever your D3 code grabs the document replace that document element with the node. Then export that node into the file with your React Component.


    import d3 from 'd3';
    var node = document.createElement('div');

    var width = 960,
        height = 500;

    var svg = d3.select(node).append("svg")
        .attr("width", width)
        .attr("height", height);

    var defs = svg.append("defs");

     defs.append("clipPath")
        .attr("id", "circle1")
      .append("circle")
        .attr("cx", 350)
        .attr("cy", 200)
        .attr("r", 180);

    defs.append("clipPath")
        .attr("id", "circle2")
      .append("circle")
        .attr("cx", 550)
        .attr("cy", 200)
        .attr("r", 180);

     module.exports = node


[React Code](https://github.com/react-d3-library/react-d3-library/wiki/React-Code)