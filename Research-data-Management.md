Research Data Management (RDM) is a set of processes, practices, rules, tools, and methods that are applied to a data-intensive project in order to enhance and regulate the planning, acquisition, quality assurance and control, integration, analysis, publishing, and preserving of data.
RDM is usually governed by a data lifecycle.
Based on the goals of a project, the target discipline, and whether the data is in its active or stationed phases, a specific data lifecycle may fit better.
There are a number of data life cycles available nowadays, e.g., [DataOne](https://www.dataone.org/data-life-cycle), [USGS](https://www.usgs.gov/products/data-and-tools/data-management/data-lifecycle), [DCC](http://www.dcc.ac.uk/resources/curation-lifecycle-model), and [GFBio](https://www.gfbio.org/training/materials/data-lifecycle). A brief introduction to the more widely-used ones is provided in the following sections.

## 1. DataOne
DataOne has introduced a data lifecycle for the field of ecology and environmental sciences but it is generic enough that can be easily adapted to the needs of other domains.

![The DataOne Lifecycle](https://raw.githubusercontent.com/wiki/TIBHannover/ldm.base/images/dataone_lifecycle.png)

It is a sequence of steps that are advised to be performed in order. However, practitioners can customize the contents of the steps or bypass them if no action is provisioned.

## 2. GFBio
GFBio data lifecycle is based on that of DataOne, with direct navigation paths between non-neighboring steps.

![The GfBio Lifecycle](https://raw.githubusercontent.com/wiki/TIBHannover/ldm.base/images/gfbio_lifecycle.png)

These jumps allow the researchers to customize the lifecycle according to their needs and bypass the steps that are not needed in a specific project.

## 3. USGS
The United States Geological Survey (USGS) has distinguished between operational and administrative (supportive) activities. Operational activities are still sequential. The whole sequence can however iterate. The administrative activities are designed to be continuous and ambient, meaning that they should be done all along the project lifecycle without any imposed order.

![The USGS Lifecycle](https://raw.githubusercontent.com/wiki/TIBHannover/ldm.base/images/usgs_lifecycle.jpg)

This process model build a rotary ring of operation activities alongside a set of administrative ones that can be performed at any given time. This practice not only creates a cleaner and more focused research-related pipeline but also allows for performing parallel execution of activities. For example, while data is produced by a sensor network or a series of satellite images are steamed to the lab, data quality control procedures can be engaged. Data annotation can be conducted in parallel, too.

## 4. DCC
DCC Curation Lifecycle Model approaches the data management from the curation and preserving perspective.

![The DCC Lifecycle](https://raw.githubusercontent.com/wiki/TIBHannover/ldm.base/images/dcc_lifecycle.png)

Combining all the above-mentioned data lifecycles yields the following working areas: Planning, Acquisition, Quality control and assurance, Integrating, Analysis, Describing, Disseminating, Management, and Maintenance. In the following sections, each of these working areas is explained in more details.

In the planning package, activities to define the data acquisition plan, roles, responsibilities, and skill set required are planned. The project outcome and artifacts, specify resources, materials, and tools are also defined. Additionally, quality criteria and evaluation process, data storage, preserving, and dissemination plans should also be set. In many domains, it is also required that data sensitivity is identified and anonymization methods and tools are chosen.

In the acquisition package, based on the plans, data collection, buying, or obtaining data from the chosen sources are initiated. The data must be evaluated for suitability and quality according to the set project policies. The data should be organized according to the project and/or institute’s conventions and guidelines. Also, based on the storage and dissemination plans, the data must be stored and/or archived.

Data needs to maintain a specific quality level. It can be achieved by a combination of quality assurance as well as quality control practices. The data that is collected or produced by the project may go under a workflow of assurance and control. However, the externally-produced data that obtained in its final form may be controlled for compliance with the quality criteria of the project. As some good practices, try to identify reliable sources of data and obtain the data only from those sources.

In order to share or enable reuse of data and in many cases in order to be able to publish the data, it must be described. The conventional way to describe the data is to enrich it by additional metadata. Metadata should serve the purpose, and because there are different purposes, there are various metadata schemas. The metadata schema can be chosen based on the requirements of the project, funding agency, publishing agency, DOI providers, etc. It is also possible that a single dataset is described by more than one metadata. Therefore, choosing the meta schema(s) at the planning (and possibly later at the publishing) phase is important. Metadata schema in general contain elements to describe the project, the people, the methods, the temporal and spatial extents, the data/artifacts, and the data processing and quality methods and indicators. In some cases, the schema of the data itself is also described as a part of metadata.

Maintaining the resources, tools, materials, and artifacts are among common and continuous operations that must be planned and performed in and data-intensive project. Installing and maintaining all the devices, hardware, software, licenses, as well as calibrating and setting them up are among the activities. In addition, having backup/restore procedures defined, testing these procedures from time to time, and reporting on the results are also parts of good maintenance. Backing up the data (while being sure that it is restorable) on a secure media will save time and money in disasters. And disasters are more frequent in digital world than one may anticipate!

Data integration can happen at syntax or semantic levels. A data scientist may change the temporal resolution of a dataset to align it with another dataset, she may split or merge the variables or apply different transformation on them to make the data suitable for consumption or analysis. The data integration may be needed throughout the project and be repeated several times. Tool support and provenance are important components of a well-performed and reproducible data integration.

At different stages of the project, the data needs to be shared or published either as a standalone product or as a part of the research findings. Data owners may decide to publish only a fragment of the data, to transform it to a lower resolution, or to anonymize it before publishing. Hence, there is a set of preprocessing steps to prepare the data for publishing. It is advised that these steps are preserved as a part of the provenance of the data so that in case, the published data product can be reproduced from the original data. Another important factor to be considered is the regulations imposed on the dataset by the data publisher. These regulations can be as simple as a applying a specific file format or as complex as ownership and copyright. It is not uncommon however, to publish a dataset in various formats e.g., web-view, print-view, or CSV. Also, some publishers provide access to the dataset only through their own APIs. This may make data queryable, therefore, one can ask for a portion of the data. Making data available publicly (under a selected access policy) may require the data owner or the publisher to make the data citable. Citability has at least two requirements: a long-term archival and a persistent identifier. The long-term archival service is usually realized by the usage of a data repository system. The persistent identifier on the other hand, is, in most of the cases, an independent service that, under an agreement, provides the PID for a long time provided that its requirements are satisfied. These requirements may include a small metadata about the dataset and a hosting repository with a unique URI or a landing page that provides access to the dataset. Many repositories provide functionality to preserve data for long term and obtain PIDs.

All the above-mentioned activities need to be planned, coordinated, distributed among the staff and executed. The execution must be measured, monitored, and corrected when needed. Status, risks, deviations from plans, as well as intermediate results must be communicated in the team. Trade-offs between budget, effort, duration, and deliverables must be achieved and decisions should be made. Organizing administrative and supportive tasks are also important for the smooth progress of the project.

LDM supports many of the above-mentioned working packages and activities. However, it is a configurable and customizable system. In order to adapt it the requirements of different research communities, LDM is released in different distributions.
