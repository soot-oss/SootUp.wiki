The Type Hierarchy Algorithm is graph-based. By iterating over all classes in the `View` once, it allocates and connects graph nodes in the following manner:

![Type Hierarchy Graph](https://i.imgur.com/fzoXbgN.png)

Each green node corresponds to an interface and each yellow node corresponds to a class. 

An _interface node_ contains edges to the interfaces it extends (`extendedInterfaces`) and to the interfaces that are extending it (`extendingInterfaces`). Additionally, there are edges to _class nodes_ that directly implement the interface (`directImplementers`). For example, `HashSet` is a direct implementer of `Set`, but `LinkedHashSet` is not.

A _class node_ on the other hand contains an edge to its `superClass` (if present), edges to its `directSubclasses` and edges to its directly `implementedInterfaces`.

To find all implementers of an interface or all subclasses of a class transitively, we only need to traverse the subgraph of the corresponding node. For example, if we would like to find all implementers of `Collection` in the above example, we would first retrieve the node for `Collection` through a `HashMap` that stores references to all nodes. After that, we would visit `Set` and then recursively the subgraph of `Set`.

To transitively find all interfaces implemented by a class, we perform the same operation, except upwards instead of downwards in the graph.

**Note: In the actual implementation, nodes are not doubly-linked, as the used graph library provides a way to get both incoming and outgoing edges.**