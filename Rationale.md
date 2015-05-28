# Rational for a Semantic Web implementation of Darwin Core #

## Background and definitions ##
The DwC standard itself is a general-use<sup>1</sup> vocabulary that defines terms which can be used to facilitate the sharing of information about biological diversity.<sup>2</sup>  As such, it does not have any prescribed methods of implementation.  At the present time, there are guides for implementing DwC in text files<sup>3</sup> and in XML<sup>4</sup>. Since September 2010, there has been significant discussion about how terms in the Darwin Core (DwC) standard could be used as properties to describe resources using Resource Description Framework (RDF).<sup>5</sup>

RDF differs from other methods of information transfer in that it does not assume that there is a designated recipient of the information, nor does it assume that the recipient has preexisting knowledge of how the information should be understood.  RDF is designed to permit the "discovery" of information by an undetermined recipient, and as such it is necessary to provide the recipient with all of the information that they would need to understand the information received.  This is different from a text transfer in which the sender and receiver would agree in advance what fields would be included and the format of the file that contains them or an XML transfer where a schema may be used to spell out the number,types, and permitted order of fields in the XML document used to transfer the information.  The other assumption is that the recipient will be a computer (or perhaps more accurately a computer program, known as "the consuming application" or "client") that is not necessarily under the guidance of a human.  The relevance of the lack of preexisting knowledge about a resource in the biodiversity informatics community is summed up thus: "Biodiversity research is typically carried out by combining data of different kinds from multiple sources.  The providers of data do not know who will use their data or how it will be combined with data from other sources.  The consumer needs some level of commonality across all the data received so that it can be combined for analysis without the need to write computer software for every new combination."<sup>6</sup>

RDF itself does not have a single method of representation ("serialization").  It can be represented by diagrams ("graphs") or text formats such as N3 <sup>7</sup>.  However, the default serialization when a URI is "looked up" (dereferenced) by a computer is XML.

RDF itself is simply a way to describe the properties of "things" (resources).  RDF can be "used" by different communities to serve various purposes.  One such community is "Linked Data" or "Linked Open Data" (LOD). Linked Data "a recommended best practice for exposing, sharing, and connecting pieces of data, information, and knowledge on the Semantic Web using URIs and RDF."<sup>8</sup> Some draw a distinction between the goals of LOD and "the Semantic Web"<sup>9</sup>.  Whereas LOD is focused on exposing and collecting large amounts of information with minimal effort, the Semantic Web is more restrictive because it focuses effort on only asserting things that are true and subject to tractable reasoning.<sup>10</sup>  If the primary purpose of terms used in RDF is to link one resource to another, those terms can be defined simply using the RDF Vocabulary Description Language (RDFS)<sup>11</sup>.  However, if terms are intended to convey more meaning and be used to enable reasoning, they may be given more complex definitions using the Web Ontology Language (OWL).<sup>12</sup>

<sup>1</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/000013.html

<sup>2</sup> http://rs.tdwg.org/dwc/index.htm

<sup>3</sup> http://rs.tdwg.org/dwc/terms/guides/text/index.htm

<sup>4</sup> http://rs.tdwg.org/dwc/terms/guides/xml/index.htm

<sup>5</sup> http://www.w3.org/RDF/

<sup>6</sup> TDWG Technical Roadmap 2007. http://wiki.tdwg.org/twiki/pub/TAG/RoadMap2007/TAG_Roadmap_2007_final.pdf

<sup>7</sup> http://www.w3.org/DesignIssues/Notation3

<sup>8</sup> http://linkeddata.org/

<sup>9</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001707.html

<sup>10</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001968.html

<sup>11</sup> http://www.w3.org/TR/rdf-schema/

<sup>12</sup> http://www.w3.org/TR/owl2-overview/

## Properties in RDF ##

Because of the "self-explanatory" nature of RDF, general guidelines<sup>1</sup> must be followed in constructing it to permit a non-human client to "understand" what it means without help other than what the client can discover on its own.  Each unit of information (known as a "triple") is like a sentence consisting of a subject, a predicate, and an object.  The subject is represented by a URI (Uniform Resource Identifier) which in the context of the biodiversity domain would be a globally unique identifier (GUID) for the "thing" (known as a **resource**) being described.  The predicate designates the relationship between the subject and the object.  The predicate is a generally a property of the thing that is being described (i.e. the subject).  If the property is described by text, it is called a **data property** and the object is called a "literal".  If the property is a relationship with another resource, the object is the URI of another resource and the property is called an **object property**.

Predicates are actually URIs themselves. For example
```
http://purl.org/dc/terms/title
```
is the Dublin Core (DCMI) term<sup>2</sup> for the title of a resource.  The first part of the URI (the **namespace**)is often abbreviated.  "http://purl.org/dc/terms/" may be abbreviated "dcterms:" which would make the abbreviated URI of the predicate "dcterms:title". Although in theory a client can figure out what a predicate "means" by looking up (dereferencing<sup>3</sup>) its URI, some URIs won't actually dereference and as a practical matter the information provided doesn't really tell the client much.  In the case of dcterms:title,<sup>4</sup> a client could learn that it is a property whose object is a literal and that its label is "Title".  That's not really very informative for a computer.  What makes dcterms:title useful is that it is "well-known", i.e. a lot of people who are writing client applications know what dcterms:title is intended to mean and they can therefore do something useful with it.

What this means is that unless predicates describe properties using well-known terms, the information that they impart is close to useless.  For that reason, it is most practical to describe the properties of a resource using a vocabulary that is well-known to the community that is likely to be creating applications that will make use of the information.  In the case of the biodiversity community, Darwin Core terms are probably the best known and therefore would be the best candidates to serve as descriptive properties.

There are many DwC terms<sup>5</sup> that are suitable for use as data properties having literal objects.  Unfortunately, there are either few or no DwC terms that are suitable for use as object properties having URI objects.  These properties are needed to describe how a resource in one class is related to a resource in another class.  DwC defines a number of terms whose names end in "ID", e.g. occurrenceID, eventID, taxonID, etc.  It is not clear whether these terms should refer to the identifier of the subject itself, or whether they should refer to the identifier of the object of a property.<sup>6</sup>  They are used both ways in examples given for XML<sup>7</sup>, and apparently they can be used however the user prefers.<sup>8</sup>  The lack of clarity about the DwC "ID" terms make them unsuitable for use as object properties.  There have been several suggested solutions for the lack of object properties in DwC, including developing social conventions<sup>9</sup>, using existing terms to refer to URIs and applying rdfs:label properties to identify the string versions<sup>10</sup>, using the same term names but putting them in different namespaces<sup>11</sup>, and creating new terms specifically designed to be object properties<sup>12</sup>.

<sup>1</sup> http://www.w3.org/TR/rdf-primer/

<sup>2</sup> http://dublincore.org/documents/dcmi-terms/

<sup>3</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001670.html

<sup>4</sup> http://purl.org/dc/terms/title

<sup>5</sup> http://rs.tdwg.org/dwc/terms/index.htm

<sup>6</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-August/000061.html

<sup>7</sup> http://rs.tdwg.org/dwc/terms/guides/xml/index.htm

<sup>8</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-September/000050.html

<sup>9</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/000011.html

<sup>10</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-September/000057.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-October/000010.html

<sup>11</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/000013.html

<sup>12</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-September/000054.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001788.html

## Why do we need an "RDF version" of DwC? ##

A major imperative is that the best practices for implementing globally unique identifiers (GUIDs) requires that GUIDs in the biodiversity informatics community be in the form of URIs. Those URIs should be resolvable and the default metadata response format should be RDF serialized as XML.<sup>1</sup>  The Global Biodiversity Information Facility (GBIF) encourages the use of URIs and encourages data providers to deploy RDF services.<sup>2</sup>  Major efforts such as BiSciCol<sup>3</sup> are designing their implementations around HTTP URI GUIDs with the assumption that they will dereference to produce RDF.  "If GUIDs are used to uniquely identify 'pieces' of data we need to have a shared understanding of what we mean by a 'piece of data' i.e. what kind [of](of.md) thing is it that a particular id applies to, a specimen, a person, an observation, a complete data set.  We also need to have a shared understanding of at least some of the properties we use to describe these things. ... HTTP should be thought of as the universal syntax for addressable resources."<sup>4</sup>

Exposing metadata as Linked Data makes it possible for small institutions to participate in large-scale "cloud computing" efforts to aggregate metadata.

Referring to resources as URIs provides a stable point of reference despite changes of name or changing metadata.<sup>5</sup>

Aggregated RDF metadata can be stored efficiently in the form of triples<sup>6</sup> and queried using SPARQL to discover relationships that might not have otherwise been discovered.<sup>7</sup>

Metadata from our biodiversity informatics community can be integrated with metadata provided by other communities who are already adopting the Linked Data/Semantic Web approach.<sup>8</sup>

<sup>1</sup> TDWG GUID Applicability Statement, recommendations 2, 7, and 10. http://www.tdwg.org/standards/150

<sup>2</sup> Adoption of Persistent Identifiers for Biodiversity Informatics, recommendations 4 and 9.  http://www2.gbif.org/Persistent-Identifiers.pdf

<sup>3</sup> http://biscicol.blogspot.com/

<sup>4</sup> TDWG Technical Roadmap 2008. http://www.tdwg.org/fileadmin/subgroups/tag/TAG_Roadmap_2008.pdf

<sup>5</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001825.html

<sup>6</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-September/000054.html

<sup>7</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001929.html

<sup>8</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001736.html

## Do we need an RDF version/guide/representation of Darwin Core? ##

Judge for yourself:

1. http://lists.tdwg.org/pipermail/tdwg-content/2010-September/000050.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-October/000013.html

2. http://lists.tdwg.org/pipermail/tdwg-content/2010-September/000058.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001678.html

3. http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001584.html

4. http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001589.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001591.html

5. http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001751.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001810.html and http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001925.html

6. http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001755.html

7. http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001836.html

8. http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001956.html

9. http://lists.tdwg.org/pipermail/tdwg-content/2011-January/002265.html