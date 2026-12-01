---
layout: default
---

# TaxonWorks in production at the Species File Group
_Last updated 2026/11/30. Changes are announced on [SFG Announce](/about.html#sfg-announce), our [chat channels](/about.html#contact), news items inside TaxonWorks, and by tracking notifications on the GitHub repository. Changes are not retroactively applicable. <a href="https://github.com/SpeciesFileGroup/speciesfilegroup.github.io/commits/main/docs/taxonworks_in_production_at_sfg.md">Review all changes.</a>_

## Background
Before reaching this point you have likely read our <a href="/docs/sfg_norms.html">community norms</a> and <a href="/docs/working_with_sfg.html">working with us</a> documents. _If you have not then please do so first._ 

## Why this document?
The Species File Group seeks to be open and transparent. This document is here to help to communicate the relationship between Species File Group collaborations pertaining to their production-instances of TaxonWorks. It is provided as a resource so that collaborating scientific parties: 1) the Species File Group (**SFG**), and 2) scientists who use an instance of TaxonWorks the **SFG** maintains (**scientists**), can better collaborate, communicate, and understand each other's roles. Collectively, **scientists** and the **SFG** form part of the global **TaxonWorks community**. 

We ask that collaborating **scientists** read this document before they begin to use a production instance of TaxonWorks maintained by the **SFG**. 

## Scope 
There is no one version of TaxonWorks, rather it is [free software](https://taxonworks.org) intended for use by anyone. The **SFG**'s long-term goal is to make TaxonWorks ubiquitous, usable anywhere by anyone. The **SFG** is working to make TaxonWorks community-supported and maintained software, i.e. we strive for a future where the **SFG** is _not_ the primary nexus for TaxonWorks developments.

* This document pertains only to the production instance(s the **SFG** maintain(s), at present exclusively at https://sfg.taxonworks.org.
* This document _does not apply to_ any other collaboration, planned or existing, including public pages derived from data within https://sfg.taxonworks.org.
* Some aspects of this document do not pertain to **scientists** at the Illinois Natural History Survey.

## Memorandum of understanding

### This document
* _This is not a legal document but rather a means of communicating aspects of our scientific collaborations. It is a non-binding memorandum of understanding._
* The **SFG** is unable to provide any legal guarantees or advice regarding any of our collaborations. We're all **scientists** doing science, collectively we do our best.

### TaxonWorks and the Species File Group
* The **SFG** will develop TaxonWorks in accordance with its [open-source license](https://github.com/SpeciesFileGroup/taxonworks). 
* The **SFG** will announce as far in advance as possible as to any:
  * Stoppages in development
  * Planned changes to availability (> 8 hours) of https://sfg.taxonworks.org via [SFG Announce](/about.html#sfg-announce)
  * Major changes (e.g. cost or restriction related) to this document (see note at top)
  * Major events that may impact our current development plan and philosophy for TaxonWorks
* If the **SFG** ceases to support TaxonWorks as a collaborative-resource, then the **SFG** will:
  * Notify **scientists** at least 4 months before the resource ends, or as soon as possible pending unforeseen events
  * Encourage **scientists** to generate a complete dump of their data in "raw" SQL format (task currently available)
  * Permanently archive and make accessible via publicly available resources (e.g. GitHub, Zenodo, etc.) all supporting data that is cross-project in SQL and CSV formats
  * To the extent possible document how **scientists** can migrate to another resource hosting TaxonWorks

### Scientists using TaxonWorks
* If you use TaxonWorks, then regardless of your role, and how you see yourself, the **SFG** considers you a **scientist**. Your actions are part of the Materials and Methods of long-term science. 
* **Scientists** understand that regardless of the perceived permanency of resources, things may change.  
* **Scientists** understand that they can help the TaxonWorks community group in many different ways, and that this growth will in turn help others.  A larger community means more resources, which in turn results in greater longevity (in theory).
* **Scientists** understand that the **SFG** resources regarding TaxonWorks are attempts to help _you_ steward your scientific data, the **SFG** are not stewards of _your_ data.
* **Scientists** understand that their use of https://sfg.taxonworks.org is as-is, collaborations therein do not mean that downstream services, for example providing publicly accessible sites that showcase their data, will also be available.

### Code of Conduct
The **TaxonWorks community** follows a [Code of Conduct](https://github.com/SpeciesFileGroup/taxonworks/blob/development/CODE_OF_CONDUCT.md).  **Scientists** using TaxonWorks are part of this community. 

* Don't abuse our collaborations by doing things that are illegal or simply unacceptable.  Our collaboration is no different than any other between you and any of your other scientific peers, you wouldn't abuse those collaborations, don't abuse ours.

### Data 

#### Governance
_Pertaining to data within a closed, research-facilitating TaxonWorks project._

* **Scientists** govern the data in their projects.
* Some types of data are collectively curated by the **TaxonWorks Community** (**Community Data**). **Community Data** are indicated as such on the `Data` tab of TaxonWorks' `Hub` page, for example `Sources`, `People`, and `Repositories`. **Community Data** are always shared and curated together.
* Data in TaxonWorks at SFG are closed to outside access unless **scientists** enable the data-sharing API for their project. _Governance of those data/projects is out of the scope of this document._
* Other instances of TaxonWorks are responsible for their own Data Governance.
* `Project administrators` may add collaborating **scientists**. _We strongly recommend that before doing so this document is shared with those **scientists**._

_All data, in all projects are also subject to being seen, and acted on by request (e.g. collaborating on a curating script), by **SFG** members with "Admin" roles and/or **SFG** core developers. Presently there are fewer than 10 people with these roles._

#### Backups 
* Backups are made in 4 hour windows.
* Backups presently exist on local and international sites.
* It is critical that **scientists** routinely download their project data and back it up independently. Use the `Project data overview and download` task and the `Document` and `Image` filters to do this.  _We anticipate this becoming a requirement for collaboration in 2027._
* Being able to work with TaxonWorks locally via these downloads sets it apart. Taking advantage of this functionality and gaining expertise on this front builds resilience to **scientist's** projects.

#### Personal metadata
TaxonWorks places a very high importance on the concept of provenance, where data comes from. This is done to systematically improve the data, not to characterize its **scientists**.

* All attributes recorded per `User` (**scientist**) are [described here](https://github.com/SpeciesFileGroup/taxonworks/blob/development/app/models/user.rb). These data are recorded for login, login security, and tracking time spent in the system.
* All records have `Housekeeping` data attached to them, which include created/updated user IDs and timestamps. 
* **Scientists** may optionally link themselves to a `Person` record, which may include personal identifiers like ORCiD and WikiData identifiers. This is an opt-in.
* Only one `User` profile per **scientist** (human) is allowed.  
* A single `User` profile may not be used by multiple **scientists**, for example you may not make a generic  "student worker" account for use by many.

_Users using bots to script-curate data are becoming a reality. We have no fixed policy on this. Please be transparent and talk with **SFG** and our community  before working in this manner._

#### Orphaned projects
The **SFG** strives to see communities develop around TaxonWorks projects. For any number of reasons these communities may disappear over time.

 **SFG** _may_ consider a project, and its data, as orphaned if:

 * No data curation outside that by **SFG** has occurred within the past 3 years (from the present date).
 * Over the course of one year, reasonable attempts at initiating communication with collaborating project administrators have completely failed. This does not mean there are communication requirements, only that if attempts systematically fail, then there may be consequences.

 _Among other possibilities orphaned projects may be re-opened to new curators, merged into existing projects, or archived and removed._

### Violating community norms
* We expect **SFG** and **scientists** to proactively identify and address community violations, together.
* **Scientists** in projects systematically violating community norms, to the extent that addressing violations becomes untenable, will lose access to their TaxonWorks project(s).  Loss of access is at the sole discretion of the **SFG**. We don't expect to get to this point as it means collective failure.
* If **scientists** lose access because of violations, and they have the role of `Project Administrator`, then they will be able to download a complete snapshot of their TaxonWorks data via existing mechanisms before they lose access. _Any project member can already do this, at any time._

## Questions and feedback
Questions, concerns, and suggestions for improvement to this document, and any of the resources the **SFG** participates in, can be added to [this repository via its issue tracker](https://github.com/SpeciesFileGroup/speciesfilegroup.github.io/issues). Private concerns can be addressed to Deborah Paul or Matt Yoder.

## FAQ

### Does the SFG charge for use of https://sfg.taxonworks.org?
No. This is an open collaboration, in turn the **SFG** hopes that our collaborating **scientists** will help [contribute back to the community](https://docs.taxonworks.org/develop/contributing.html).

### Will the SFG ever charge for use of https://sfg.taxonworks.org?
As a foundation funded group we hope to do as much as we can to support the global biodiversity informatics community with the resources and people we have. As our collaborators grow we would be naive to not be realistic about the costs of these collaborations. 

As of now we are committed to growing our collaborations in the manner described here, until at least **January 1st, 2028**. Assessments of where we are at happen at and around our annual [TaxonWorks Together](https://together.taxonworks.org). If changes are anticipated then there will be an open forum at TaxonWorks Together to discuss and plan a route forward. These reviews may precipitate change, but it's in the best interests of the SFG and our collaborators to see that these changes are not drastic. We anticipate similar reviews on a multi-year (3-5) cycle. The primary purpose of these is to keep communication open, not to figure out a way to charge our collaborators. We really, really, really, don't want to have to do that if at all possible.

### If the SFG charges for the use of https://sfg.taxonworks.org will I have an option to migrate from it to somewhere else offering TaxonWorks as a service?
If we ever get to a point where we are forced to have to charge we will outline steps, far in advance, for you to take our collaboration and move it. We can't promise that there will be free services elsewhere, but we can promise that if we cease to host https://sfg.taxonworks.org then there will be a lot of documentation and discussion as to where to go next, and that the underlying software existing at that point will remain open-source so that others can offer services if they have the means.







