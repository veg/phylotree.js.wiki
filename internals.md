Supporting ("internal") functions used by phylotree.js, some of which are accessible (and even essential) for applications.

<a name="template" href="#d3_phylotree_newick_parser">#</a> <b>d3_phylotree_newick_parser</b>(*string, [bootstrap]*)

Converts a Newick tree string into an hierarchical object suitable for consumption by phylotree.js. If specified and truthy, *bootstrap* instructs `d3_phylotree_newick_parser` to treat internal node names as bootstrap support values.
Returns an object with two fields:

* *error* : null if parsing was successful, otherwise a description of the error
* *json* : an hierarchical representation of the tree object (see below) if successfully parsed, otherwise null.

The `json` key is instantiated with [node](internal#node) objects that will be populated with the following keys (also see examples below)

* *name* - the name of the node
* *original_child_oder* - the order (left-to-right) in which this node appeared in its parents children list
* *children* - null for leafs, otherwise an array of `node` objects
* [*bootstrap_values*] - if available, bootstrap (or other) support for the node/split/branch
* [*attribute*] - if available, the value following the ':' in the Newick string; usually a branch length
* *annotation* - any string included in [] following the node definition (see example below).

***Examples***

```
var newick_string = ((a:0.1[color=red],b:0.2)0.9:0.1, c:0.05, d:0.075);
d3_phylotree_newick_parser (newick_string);
```

yields

```
{"error": null
 "json" : {
    "name": "root",
    "children": [
        {
            "name": "0.9",
            "original_child_order": 1,
            "children": [
                {
                    "name": "a",
                    "original_child_order": 1,
                    "attribute": "0.1",
                    "annotation": "color=red"
                },
                {
                    "name": "b",
                    "original_child_order": 2,
                    "attribute": "0.2",
                    "annotation": ""
                }
            ],
            "attribute": "0.1",
            "annotation": ""
        },
        {
            "name": "c",
            "original_child_order": 2,
            "attribute": "0.05",
            "annotation": ""
        },
        {
            "name": "d",
            "original_child_order": 3,
            "attribute": "0.075",
            "annotation": ""
        }
    ]
 }
}
```

whereas, calling 

```
d3_phylotree_newick_parser (newick_string, true);
```

modifies the entry for the only non-root internal node to

```
{
    "name": null,
    "original_child_order": 1,
    "children": [
        {
            "name": "a",
            "original_child_order": 1,
            "attribute": "0.1",
            "annotation": ""
        },
        {
            "name": "b",
            "original_child_order": 2,
            "attribute": "0.2",
            "annotation": ""
        }
    ],
    "bootstrap_values": "0.9",
    "attribute": "0.1",
    "annotation": ""
},
```