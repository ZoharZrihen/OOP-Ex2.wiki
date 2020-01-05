== Class Graph_Algo ==

This class represents the "regular" Graph Theory algorithms including:
IsConnected - Checks if the graph is connected - if you can travel the graph from any node to any node

Shortest Path - There are three different algorithms: one returns the shortest distance between two nodes, another returns a list representing the shortest path between nodes, and a third returns a list representing the shortest path between a collection of nodes 
  
The class also implements the following methods: Copy, Initialize and Save (to text file) and more..

== Public Methods ==
'''void init(graph g)''' - Initialize graph parameters from a graph

'''void init(String file_name)''' - Initialize a graph from serializable file

'''void save(String file_name)''' - saves a graph to serializable file

'''boolean isConnected()''' - returns true if and only if there is a valid path from EVREY node to each node

'''double shortestPathDist(int src, int dest)''' - returns the length of the shortest path between two nodes

'''List<node_data> shortestPath(int src, int dest)''' - returns an ordered list of nodes, representing the shortest path

'''List<node_data> TSP(List<Integer> targets) ''' - computes a relatively short path which visit each node in the targets List

'''graph copy()''' - creates a deep copy of a graph

== Constructors ==

'''public Graph_Algo(graph graph)''' - c'tor creates graph_algo from a graph

'''public Graph_Algo()''' - default c'tor creates an empty graph