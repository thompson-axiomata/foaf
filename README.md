## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> FOAF (Friend of a Friend) · Independent study guide

[Explore FOAF in WebVOWL](https://webvowl.thompsonaxiomata.com/#foaf-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#foaf-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/foaf/) · [Publisher resource](https://xmlns.com/foaf/spec/)

0.99 · 2014-01-14 · FOAF Project. RDF vocabulary linked by the FOAF specification. [Publisher source](https://xmlns.com/foaf/spec/index.rdf)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="FOAF architecture: agents, work, accounts"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/foaf/"><img src="https://raw.githubusercontent.com/thompson-axiomata/foaf/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of FOAF (Friend of a Friend), vocabulary"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/foaf/) · 12 classes, 51 properties |
| **Persistent IRI** | <http://xmlns.com/foaf/0.1/> (publisher namespace) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/foaf> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/foaf/> |
| **License** | [CC BY 1.0 (specification)](https://xmlns.com/foaf/spec/) |

Trace a person to a document they made. Keep the person distinct from the page describing them.

```mermaid
flowchart LR
    A["Researcher"] -->|"knows"| B["Colleague"]
    B -->|"made"| C["Document"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [foaf/foaf](https://github.com/foaf/foaf) at [`24f1fd0766`](https://github.com/foaf/foaf/commit/24f1fd07665cbd20af7ebafe044e025bb22a4a65). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/foaf/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=foaf">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=foaf">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=foaf">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=foaf">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=foaf">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=foaf">Book a call</a></p>

---

# foaf

These files are currently a (problematic but indicative) 2015 reflection of the main FOAF project Subversion repository into Github.

Historically we had two repos: foaf/ which was the core specs, and foaftown/ which was a more random scratchpad.

We aim to ultimately treat this git repo as primary, and the svn as either frozen or (if someone does the work) something that can be sync'd with latest state of git master branch. 

As of late 2023, these repos should not be considered authoritative. We are still slowly working through a screwup dating from a rushed cleanup in 2022. The problem stems from having files in AWS Cloud including a collection of snapshots and volumes, where important data (the Subversion database with filesystem histories) ended up being recorded only in AWS EC2 snapshots. Unfortunately a migration out to GCP hosting (long story short) made the situation worse rather than better. As a stopgap the currently serving sites are slightly rolled back to the versions recorded in this repository. libbymiller and danbri are working to improve the situation, and to get us to a more modern environment where sysadmin chores can more easily be shared amongst collaborators. 
