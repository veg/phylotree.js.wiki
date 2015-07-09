> [Wiki](Home)

phylotree.js defines an object generator in the D3 namespace: `d3.layout.phylotree` which is *derived* (in the JavaScript sense) from [d3.layout.hierarchy](https://github.com/mbostock/d3/wiki/Hierarchy-Layout#hierarchy), with all of its functions and elements. Utility (global) functions and variables are prefixed with `d3_phylotree`

phylotree.js uses [semantic versioning](http://semver.org).

Available topics

* [Core](#core) - creating and manipulating phylotree.js objects 
* [Layout](#layout) - functions effecting and affecting tree layout and rendering
* [Options](#options) - various object-level options that control display, interactivity, etc
* [Node rendering] - functions controlling how tree nodes (tips and internal nodes) are rendered
* [Branch rendering] - functions controlling how tree branches are rendered
* [Event handling] - custom events and handlers
* [Branch selection] - functions for selecting branches based on various criteria

##Constructors

* [d3.layout.phylotree](constructors#template) - create an empty tree object.
* [phylotree](constructors#object) - an object representing the phylogenetic tree.


##Layout