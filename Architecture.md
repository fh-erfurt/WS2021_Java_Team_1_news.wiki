The news service manages articles. Articles can be saved, deleted, and also be edited. The Service also provides the functionality to filter, search and sort articles.
described in this section:
- general & detailed data structure
- general & detailed architecture
# Data structure
## Overview
This diagram doesn't include the data provided by the services appointments, faculties, and persons. The _Article_ is the main Component of this service and holds the entire information relevant for reading an article. An _ArticlePreview_ on the other hand only holds the information relevant for a preview of an _Article_ which can be shown when scrolling through a listing of articles, for example. Each _Article_ is also an _Entry_ which gives them an ID to work with.
Both _PreviewRequest_ and _RequestType_ are relevant for filtering and sorting _Articles_.
## Detailed view

# Service Architecture
## Overview
## Detailed view