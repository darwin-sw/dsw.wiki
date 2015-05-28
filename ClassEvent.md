# The Event class #
Although it is possible to assign separate space/time coordinates (i.e. time, latitude, and longitude) to each Occurrence, some users may prefer to group multiple Occurrences within a single Event.<sup>1</sup>  Likewise, several Events can occur at one defined Location at different times.  Thus the Event class functions primarily as a node to connect one or  more Occurrences to an Event, and one or more Events at a Location.<sup>2</sup>

Because the Event class represents a "join" between other classes, it is difficult to define exactly what it represents conceptually.<sup>3</sup> At a minimum, an Event represents time and Location information, but it also implies some act (e.g. collecting, photographing, etc.) so metadata related to the methodology (e.g. sampling method, effort, etc.) can be included as properties of the event.<sup>4</sup> <sup>5</sup>  The origin of the concept of Event as embodied in DwC can probably be traced back to the Association of Systematics Collections (ASC) model.<sup>6</sup> <sup>7</sup>

Although time could be described as an explicit class with its own terms<sup>8</sup>, in the current model time properties are included within the Event class (as is the case with DwC).

<sup>1</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001685.html

<sup>2</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001703.html

<sup>3</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001797.html and subsequent posts.

<sup>4</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001801.html

<sup>5</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001804.html

<sup>6</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001799.html

<sup>7</sup> http://wiki.tdwg.org/twiki/bin/viewfile/TAG/HistoricalDocuments?rev=1;filename=Ascmodrpt.pdf

<sup>8</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-October/001771.html

## Properties suitable for use in DSW (not a complete list) ##

### Data properties from DwC ###

  * **dwc:eventDate** Use ISO 8601 dates (see http://en.wikipedia.org/wiki/ISO_8601).  Note: follow the convention of DwC where eventDate includes either the date only or the date+time.  dwc:eventTime is only appropriate when the time is atomized separately from the date.  It should also be noted that ISO 8601 dates can also express date ranges.<sup>1</sup>
  * **dwc:eventRemarks** string literal
  * **dwc:samplingProtocol** string literal
  * **dwc:samplingEffort** string literal
  * **dwc:fieldNotes** string literal
  * **dwc:fieldNumber** string literal

<sup>1</sup> http://lists.tdwg.org/pipermail/tdwg-content/2010-November/001827.html

### Object properties defined in the darwin-sw ontology ###

  * **dsw:eventOf** range Occurrence
  * **dsw:locatedAt** range Location