### What's the proper 'scientific' name for a non-leaf node?
Let's call it full node for now.

From [RDF Primer](https://www.w3.org/TR/2014/NOTE-rdf11-primer-20140225/#section-data-model) :

_ Literals are basic values that are not IRIs. Examples of literals include strings such as "La Joconde", dates such as "the 4th of July, 1990" and numbers such as "3.14159". Literals are associated with a datatype enabling such values to be parsed and interpreted correctly. String literals can optionally be associated with a language tag. For example, "Léonard de Vinci" could be associated with the "fr" language tag and "李奥纳多·达·文西" with the "zh" language tag._

_Literals may only appear in the object position of a triple._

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



