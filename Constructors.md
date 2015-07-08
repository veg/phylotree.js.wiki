
<a name="template" href="#constructors">#</a> d3.layout.<b>phylotree</b>([container])

Create a phylogenetic tree viewer with default settings (which can be modified before rendering). If *container* is specified (as a CSS selector), sets the DOM element whose events will be tracked by the tree viewer to; by default this is set to `body`. If multiple tree viewers are shown on the same page, this needs to be set to different values for different objects (e.g. to enclosing `<div>` elements).

Returns a `phylotree` function (object) which is then instantiated with tree data (e.g. through Newick string). 

```
var tree_object   = d3.layout.phylotree ("#my_container");
tree_object       = tree_object (newick_string);
```

<a name="object" href="#constructors">#</a><b>phylotree</b>(data, [bootstrap values])

