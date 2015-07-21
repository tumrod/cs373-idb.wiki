#Search

To implement the search functionality in our app, we used a SwiftType search engine. We found this to be the easiest third party library we could integrate in our our website. We first made an account in their website. We then proceeded to enter the URL of our app and SwiftType went ahead and indexed our entire website. 

Indexing works like this: SwiftType servers visited all of our pages (this is called crawling) and read all the content for each page. Based on the contents, SwiftType builds an internal index, which is basically a data structure mapping from keywords to pages containing those keywords. In general, the term indexing means analyzing large amounts of data and building some sort of index to access the data in more efficient way based on some search criteria.

After SwiftType was done indexing our website, we had the option to install a search box by embedding a few lines of source code into your html. No coding at all is required for this. This would have worked fine but the main issue was that we had no control over filtering results based on AND and OR keywords, and this was a requirement stated in the project description. 

The requirement that states: “Multi-word search must show clearly marked and results followed by or results” so we were forced to look at the SwiftType API for extra control over queries and results.

##SwiftType API

The SwiftType API is great and we had no trouble reading the documentation and getting the information required. Swiftype’s API is REST-based, making it easy to use with curl or any language with a JSON parser and HTTP client.

The actual API call looked like this:

    GET: ‘https://api.swiftype.com/api/v1/engines/{engine_id}/search.json?q={query}'

Where ‘engine_id’ was provided for us when we made an account and the ‘query’ is a string with keywords separated by ‘+’ or a single word if the search is only a single word. 

For example, a call to the API with a search for the word ‘yoda’ would look like this:

    GET: ‘https://api.swiftype.com/api/v1/engines/MY_ENGINE_ID/search.json?q=yoda'

Another example, a call to the API with a search for the words ‘yoda’ and ‘vader’ would look like this:

    GET: ‘https://api.swiftype.com/api/v1/engines/MY_ENGINE_ID/search.json?q=yoda+vader'

If the response was successful, it contained JSON with the contextual results, but also all sorts of useful information regarding the specific query. For example, the response also contains a highlight field where fields that are queried during a search will return the top match (if any) in the highlight property of the results. All snippets in this form have HTML entities from the original text encoded. Actual highlighting is specified using (unencoded) <em> tags. 

We used this feature in order to display the results and link them to the appropriate page where the link was also provided alongside the highlight in the response for each result. With the highlight section it is easy to point out where exactly in the text your keyword was picked up.

In case of invalid or missing parameters, the API would return an HTTP 400 code and a JSON message explaining the validation error.

##Multi-word search requirement

In order to have multi-word search show clearly marked AND results followed by OR results, we essentially made two different queries whenever we two or more keywords were entered in the search, one with all the keywords AND’ed together and the other one with all of them OR’ed together.

For example, an AND call to the API with a search for the words ‘yoda’ and ‘vader’ would look like this:

    GET: ‘https://api.swiftype.com/api/v1/engines/MY_ENGINE_ID/search.json?q=yoda+AND+vader'

While a OR call to the API with a search for the words ‘yoda’ and ‘vader’ would look like this:

    GET: ‘https://api.swiftype.com/api/v1/engines/MY_ENGINE_ID/search.json?q=yoda+OR+vader'

It is important to point out that the AND and OR keywords are all upper case, they have to be in order for SwiftType to pick up your intention with the search. This was not made clear in their API documentation, it took our team a long time to figure out this is how you differentiate between the two types of searches. 

##Other Notes

We should note that Swiftype HTTP API is straightforward to use, but in some cases it may be easier to interact with the API with the help of a client library. There is a Swiftype API Client for Python that makes interaction app to SwiftType interact much easier, but for our purposes that seemed like overkill. A simple REST call to the HTTP client was all we needed in order to get the information that we were looking for. 