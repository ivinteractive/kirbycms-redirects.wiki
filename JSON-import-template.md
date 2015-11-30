##Formatting JSON for imports to the redirects list

JSON should be formatted as an array consisting of each redirect as an object that includes the values for the old URI, new URI, and the optional boolean for whether it's an external link or not (whitespace doesn't matter).


`[{"old":"old_URI.htm","new":"new-uri"},{"old":"old_page.html","new":"external-link","external":true},{"old":"another_old_link.html","new":"another-new-page"}]`