We can also do queries that are in explicit SPARQL Format (https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial)

The difference is just to make a String of your SPARQL query as thus:
 - var SPARQL = `Select ?variable WHERE {
   - ?variable wdt:type wd:variable. }`

Important note: Those are \`, not '. (Backticks). This is because JavaScript only does line wrapping for literal String declaration via enclosed \` \`, not ' ' or " ".

Given that String, we can use it to make our URL to request from wikidata (assuming we have done the same imports as in the earlier tutorial for wikidata-sdk and xmlhttprequest; this is where wdk comes from):
 - var url = wdk.sparqlQuery(SPARQL);
 - xmlHttp.open("GET", url, false);
 - xmlHttp.send(null);

Now we access the obtained data as earlier:
 - xmlHttp.responseText;

This can be simplified (it will be in .json format):
 - wdk.simplify.sparqlResults(xmlHttp.responseText);

Test it out by working with both versions (simplified and not) to see what data is removed.

See the tutorial at the top of this page for examples of SPARQL queries you could use in the SPARQL variable used in wdk.sparqlQuery; this allows for full complexity in the defined request.

This approach has the same dependencies as the former tutorial: wikidata-sdk and xmlhttprequest (do the same const wdk… stuff)

See test.js file for this being used. You HAVE to have the wdt: and wd: values for the SPARQL queries, there is no literal usage there. For example, wdt:P178 is the 'type' for DEVELOPER, and wd:Q312 is the 'variable' for 'APPLE'. Gotta search those up.

Really, look at the tutorial for SPARQL, cause we can just use that directly and have it be converted to a URL by the method shown in this page.