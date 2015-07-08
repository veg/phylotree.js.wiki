
<a name="constructor" href="#constructors">#</a> d3.layout.<b>phylotree</b>([container])

Create a phylogenetic tree factory with default settings (which can be modified and then used to spawn multiple objects using the same settings). If *container* is specified (as a CSS selector), sets the DOM element whose events will be tracked by the tree viewer to; by default this is set to `body`. If multiple tree viewers are shown on the same page, this needs to be set to different values for different objects (e.g. to enclosing `<div>` elements).

Returns a phylotree factory which can then be used to instantiate objects.

```
var tree_factory = d3.layout.phylotree ("#my_container");
var tree_object  = tree_factory (newick_string);
```