# Google queries
Google queries are not case sensitive.  Google's wildcard (\*) represent a single word in a search phrase.  Adding the wildcard at beginning or end of a word will not provide any more hits than the word itself.

## Basic operators
- + forces the inclusion of the word that follows it
- double quotes:
  - a phrase is a group of words enclosed in double quotes
  - Google searches for all words in the phrase in the exact order
  - also Google does not exclude common words or symbols usually ignored
- AND:
  - AND operator implicitly added between search terms
  - for instance ```hacker cracker``` means ```hacker AND cracker```
- NOT:
  - use the - sign for excluding a word from the search
  - for instance ```hacker -cracker``` means ```hacker AND (NOT cracker)```
- OR:
  - use the | sign
  - for instance ```hacker | cracker```
- operators precedence:
  - the way Google parses the query can be a bit confusing
  - all operators have the same priority 
  - to remove any ambiguities and make the query more readable you can use parenthesis which silently ignored by Google
  - for instance ```(hacker | cracker) elite```

## URL parameters
- q: query
- lr: only return pages written in that specific language 
- hl: language for google messages and links
- num: number of results per page
- start: number of results to skip
  - to build a Google URL which returns results 101-200, use "num=100&start=100"

## Advanced operators
- by default search terms in any area of the web page: title, text, URL, ...
- basic syntax of an advanced operator is operator:search_term
- some advanced operators have a "all" variant (prefixed with all). All operators means the operator applies to all subsequent search terms, for instance ```allintitle:hacker cracker``` will look for pages with both hacker and cracker in the title. Those operators can be problematic though and do not mix well with other operators. To avoid issues use something like ```intitle:hacker intitle:cracker```.

### Mix well with other operators
- intitle: search within the title of the page
- inurl: search text within the document url
  - some limitations: inurl cannot search the protocol portion of the url, some characters may be url encoded, ...
  - some operators are more efficient at search specific parts of the url (site and filetype)
- site: narrow search to specific sites
- inanchor: locate text within link text
  - search the text representation of a link
- numrange: search for a number
  - requires two parameters, a low number and a high number, separated by a dash
  - can be shortened as low..high

### Standalone operators
- cache: show the cached version of a page
  - supply a complete url or hostname or you will get unpredictable results
- related: show related sites
  - require an url or a hostname
- define: show the defintion of a term
  - straightforward, returns definitions for a search term

### Require an additional search term
- filetype: search for files of a specific type
  - search for documents whose names end in a particular file extension
  - identical to ext operator
- daterange: search for pages published within a certain date range
  - actually more like pages indexed by google within a certain date range
  - dates must be Julian dates: number of days since january 1, 4713 BC
  - not officially supported by google

### Deprecated advanced operators
- link: search for links to a page
- info: show google summary information

# Other stuff
## Google Hacking Database
- https://www.exploit-db.com/google-hacking-database

## Google Groups
USENET newsgroups were archived by DejaNews. Google acquired DejaNews in 2001, allowing users to search the entire archive of USENET messages since 1995. Google now refers to USENET groups as Google Groups. Google Groups can be searched by going to https://groups.google.com/ and using the search interface.

## Google preferences
Go to https://www.google.com/preferences to change Google settings:
- SafeSearch
- interface language
-  ...

**Note:** you need to be signed-in to be able to save settings

## Google cache
Expand the menu close to a search result to view the page from Google cache. By default resources such as images or stylesheets are loaded from the original sites so there will be some traffic going to the original web server. To prevent any communications with the original web server, append the parameter ```&strip=1``` to the query.

## Directory listings
A directory listing is a type of web page that lists files and directories that exist on a web server. Directory listings have many faults:
- they do not prevent users from downloading certain files or accessing certain directories
- they can display information that helps an attacker learn specific details about the web server
- they do not discriminate between files that are meant to be public and those that are meant to remain behind the scenes
- they are often display accidentally, since many web servers display a directory listing if a top-level index file is missing

To find directory listings, use ```intitle:index.of "parent directory"``` or ```intitle:index.of name size```.

## Directory traversal attack
Most web servers would prevent web users to access or view files outside of the web root. However some poorly coded third-party software might allow you to do so. For instance a normal URL for a website would be http://somesadsite.com/badcode.pl?page=/index.html. This URL instructs badcode.pl to fetch the file located at /var/www/htdocs/index.html. If badcode.pl is vulnerable to directory traversal attacks, you could use something like http://somesadsite.com/badcode.pl?page=../../../etc/passwd to read system files from the web server.

There are some automated tools to find such vulnerabilities.

## Incremental substitution
A similar technique is incremental substitution: you replace numbers in a URL in an attempt to find directories or files which are hidden or unlinked from other pages. 

For instance if there is document called doc1.xls you can modify URL and attempt to fetch doc2.xls instead.

## Google alerts
- https://www.google.com/alerts
- Monitor the web for interesting new content
