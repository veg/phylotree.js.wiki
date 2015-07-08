Supporting ("internal") functions used by phylotree.js, some of which are accessible (and even essential) for applications.

<a name="template" href="#d3_phylotree_newick_parser">#</a> <b>d3_phylotree_newick_parser</b>(string, [bootstrap])

Converts a Newick tree string into an hierarchical object suitable for consumption by phylotree.js. If specified and truthy, *bootstrap* instructs `d3_phylotree_newick_parser` to treat internal node names as bootstrap support values. 

```
var newick_string = ((a:0.1,b:0.2)0.9:0.1, c:0.05, d: 0.075);
d3_phylotree_newick_parser (newick_string);

/* returns 
[Log] Object (phylotree.js, line 2059)
error: null
json: Object
angle: null
children: Array[3]
depth: 0
id: 6
name: "root"
radius: null
screen_x: 0
screen_y: 35
text_align: null
text_angle: null
x: 35
y: 0
__proto__: Object
__proto__: Object

*/

```