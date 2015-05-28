An ontology using [Darwin Core](http://rs.tdwg.org/dwc/terms/) terms to make it possible to describe biodiversity resources in the Semantic Web.

<img src='http://darwin-sw.googlecode.com/svn/trunk/img/dsw.jpg' align='center' alt='Darwin-SW Schema' width='800' />

  * Note: the trunk version 0.4 OWL file (in rdf/xml) is under revision to make it consistent with the Darwin Core RDF Guide recommendations and the proposed changes to Darwin Core classes.  That version (in rdf/xml) is [here](http://code.google.com/p/darwin-sw/source/browse/trunk/dsw.owl)
  * See the tagged version 0.3 OWL file (in rdf/xml) that is currently served when URIs are dereferenced [here](http://code.google.com/p/darwin-sw/source/browse/tags/ver-0.3/dsw.owl)
  * Currently using namespace: http://purl.org/dsw/
  * See our [Rationale](Rationale.md), [Goals](Goals.md) and DesignPrinciples
  * [Important discussion](TaxonomicHeterogeneity.md) of how to deal with taxonomic heterogeneity of 'individuals'
  * [Example RDF](http://phylodiversity.net/dsw/examples/dsw-example1.rdf)
  * [Example SPARQL queries](SparqlExamples.md)

![http://darwin-sw.googlecode.com/svn/trunk/img/dsw-class-structure.png](http://darwin-sw.googlecode.com/svn/trunk/img/dsw-class-structure.png)

Classes used by darwin-sw (with associated properties):
  * [dwc:Event](ClassEvent.md)
  * [dwc:Identification](ClassIdentification.md)
  * [dwc:Occurrence](ClassOccurrence.md)
  * [dwc:Taxon](ClassTaxon.md)
  * [dcterms:Location](ClassLocation.md)
  * foaf:Person and foaf:Document
  * [dsw:IndividualOrganism](ClassIndividual.md)
  * [dsw:Token](ClassToken.md) and [dsw:Specimen](ClassSpecimen.md)
