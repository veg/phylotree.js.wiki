Functions which implement tree layout (mapping to screen coordinates), rendering, and element styling.

<a name="placenodes" href="#placenodes">#</a> phylotree.<b>placenodes</b>(*string, [bootstrap]*)

Run a tree layout algorithm for the current settings and tree state (e.g. collapsed/hidden clades), and populate the fields of [[node|internals#node]] objects with screen coordinates and other rendering attributes. Returns `phylotree`. Note that this function does not refresh the rendering of the corresponding tree object on the screen (see [[#update|update]]).