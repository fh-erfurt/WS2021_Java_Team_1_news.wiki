The news service manages news articles. Articles can be saved, deleted, and also be edited. The Service also provides the functionality to filter, search and sort articles.
This section describes:
- general & detailed view of the data structure
- general & detailed view of the architecture
# Data structure
## Overview
This diagram doesn't include the data provided by the services appointments, faculties, and persons. The _Article_ is the main Component of this service and holds the entire information relevant for reading an article. Each _Article_ is also an _Entry_ which gives them an ID to work with. Both _PreviewRequest_ and _RequestType_ are relevant for filtering and sorting _Articles_.

![data-structure-general](https://user-images.githubusercontent.com/92719710/160001904-ac479356-9684-4840-a4d8-bcf9efb97214.svg)

## Detailed view
This is a more detailed view of the data structure with all the attributes.

![data-structure-detailed](https://user-images.githubusercontent.com/92719710/160002080-f29b1c16-0ed0-45b3-bdb3-ebdc43d6c2b9.svg)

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

![classDiagram-detailed](https://user-images.githubusercontent.com/92719710/160002313-0b91650d-24c0-40d8-aaba-8804e500d686.svg)