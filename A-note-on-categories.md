# A note on categories

One of the original goals of this project was that, if desired, the nodes linked to the central node would be the pages most relevant to central node. It was envisioned that this would be accomplished by retrieving pages with the highest number of shared categories to the central node.

Unfortunately, it was determined that no functionality exists within the Wikipedia API that allows the retrieval of a page's links in any order other than alphabetically. It is possible to retrieve all pages belonging to a certain category, however there is no way to filter this list. We briefly debated whether to include functionality that retrieved as many links as possible and then compared each page's categories. There are two major drawbacks of this approach:

1. That path would be restrictively slow for such a small addition in functionality
2. Requesting so many pages, of which the majority would be thrown out, would require an excessive amount of calls through the Wikipedia API

Out of consideration of other more pertinent features of the project and courtesy towards Wikipedia, we ultimately decided to abandon the attempts to include a categories filter.