The news service manages news articles. Articles can be saved, deleted, and also be edited. The Service also provides the functionality to filter, search and sort articles.
This section describes:
- general & detailed view of the data structure
- general & detailed view of the architecture
# Data structure
## Overview
This diagram doesn't include the data provided by the services appointments, faculties, and persons. The _Article_ is the main Component of this service and holds the entire information relevant for reading an article. An _ArticlePreview_ on the other hand only holds the information relevant for a preview of an _Article_ when scrolling through a listing of articles, for example. Each _Article_ is also an _Entry_ which gives them an ID to work with. Both _PreviewRequest_ and _RequestType_ are relevant for filtering and sorting _Articles_.

![data-structure(1)](https://user-images.githubusercontent.com/92719710/159478325-c927de0e-12a6-455c-9a81-737c8d98b66a.jpg)
## Detailed view
This is a more detailed view of the data structure with all the attributes.

![data-structure](https://user-images.githubusercontent.com/92719710/159477348-2471f0ab-11d3-4edb-9824-e47cbd8846e0.jpg)
# Service Architecture
## Overview
The service news has a 3 layered architecture. These layers are
* Presentation layer - The interface for using clients and exposing the data and functionality.
* Business layer - Contains the logic of the application for data manipulation and data preparation/mapping
* Repository - Represents the access layer to the stored data

The _yellow_ marked classes represent dev implementations

The most important class is the __NewsController__. It manages all the logic of the other classes. It contains information about the current __Repository__ and also uses the __ArticleValidator__ class to validate articles whenever they should be stored. The __ArticleRequestHandler__ manages incoming requests which are passed through the __NewsController__. Requests have a specific structure (see detailed Data Structure). 

The __NewsResourceClient__ is used to commmunicate with our Service. On our service side we implement this interface with the __NewsResource__ class. The main use for this class is to map between the different article data objects. It also uses the __NewsController__ to get access to the articles

![classDiagram-Page-2](https://user-images.githubusercontent.com/92718953/159918928-721b59b4-3fcc-464a-8121-b59ad5311b46.svg)

## Detailed view
This is a more detailed view of the service architecture with all the attributes and functions.

![classDiagram drawio](https://user-images.githubusercontent.com/92718953/159915581-5e47b0fa-aed6-4e72-a88a-b96db5109d2a.png)
.