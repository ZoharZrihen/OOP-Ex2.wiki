== Class DGraph ==

This class represents a directional weighted graph.

The class stores the information about the graph using a HashMap for the nodes - mapped by the node key, and a HashMap for the edges - mapped by the source node key, using a HashMap to the destination node.

The class also has fields representing total number of nodes and edges, and number of changes committed on the graph.
== Public Methods ==
'''graph copy()''' - creates a deep copy of the graph.

'''node_data getNode(int key)''' - returns the node of the appropriate ID.

'''edge_data getEdge(int src, int dest)''' - returns the edge of the connecting node's ID.

'''void addNode(node_data n)''' - add a new node to the graph with the given node_data.

'''void connect(int src, int dest, double w)''' - Connect a weighted edge between nodes.

'''Collection<node_data> getV()''' - returns a collection, representing all the nodes in the graph.

'''Collection<edge_data> getE(int node_id)''' - returns a collection, representing all the edges in the graph.

'''node_data removeNode(int key)''' - remove a node from the graph, and all edges associated with it.

'''edge_data removeEdge(int src, int dest)''' - remove an edge from the graph

'''int nodeSize()''' - returns the number of nodes in the graph.

'''int edgeSize()''' - returns the number of edges in the graph.

'''int getMC()''' - returns the number of changes done on the graph.

'''HashMap<Integer,node_data> getVertices()''' - returns the HashMap of the nodes.

'''HashMap<Integer,HashMap<Integer,edge_data>> getEdges()''' - returns the HashMap of the edges.
== Constructors ==

'''public DGraph()''' - default c'tor, creates empty HashMaps for the nodes and edges.

'''public DGraph(DGraph gr)''' - copy c'tor, creates a shallow copy of the graph.