### What's the proper 'scientific' name for a non-leaf node?
Let's call it full node for now.

### Linked Data is all about triples (subject, predicate, object). How do we deal with more complicated sentences, such as "Fred shares image with Carla"? 
We need to split the sentence up in multiple triples. 
"Fred owns image. Image shared with Carla. Fred trusts Carla."

### When a user creates new node, how do we avoid node duplication? 
We could search for the same node (i.e. node with name "berlin") exists and suggest the user to use it instead. (for example from the existing dbpedia graph). _Reusing/linking to existing graphs seems good!_

### Apparently content can be shared via a leaf node or by creating a new full node. Which one is better?
Currently we believe that we want to encourage creation of a full node as it brings more value to the graph (searchability, linkeability)

### When adding a new node, we can add it as inline RDF or as a separate new RDF file. What are the pros/cons of each way?

Pro inline RDF: 
* quicker parsed and search as no extra hop is necessary (to be verified in realitiy)

Pro new file: 
* easier to change location (device) of file
* better distribution (what if this one big RDF file is corrupt)



