Functions which implement tree layout (mapping to screen coordinates), rendering, and element styling.

<a name="placenodes" href="#">#</a> phylotree.<b>placenodes</b>()

Run a tree layout algorithm for the current settings and tree state (e.g. collapsed/hidden clades), and populate the fields of [[node|internals#node]] objects with screen coordinates and other rendering attributes. Returns `phylotree`. Note that this function does not refresh the rendering of the corresponding tree object on the screen (see [[update|#update]] and [[refresh||#refresh]]).

<a name="update" href="#">#</a> phylotree.<b>update</b>(*[transitions]*)

Use current coordinates (from the last call to [[placenodes|#placenodes]], or the constructor) styling and rendering settings to create appropriate SVG and JavaScript elements in the container object and the document, apply classes, and establish some event handlers (e.g. for the d3.svg.brush object to handle branch selection in interactive tree displays). 