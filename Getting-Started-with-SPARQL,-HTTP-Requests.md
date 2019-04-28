Requires two imports in your project (do this in the root location of your project via terminal command):

 - npm install wikidata-sdk --save

 - npm install xmlhttprequest --save

In your javascript file, make sure to add:
 - const wdk = require('wikidata-sdk');
 - var XMLHttpRequest = require('xmlhttprequest').XMLHttpRequest;

These make sure that the libraries are included into your project's file and can be used.

The wikidata-sdk library generates the URL to query wikidata thusly:
 - const url = wdk.searchEntities('Ingmar Bergman');

This produces:

 - https://www.wikidata.org/w/api.php?action=wbsearchentities&search=Ingmar%20Bergman&language=en&limit=20&continue=&format=json&uselang=en&type=item

Now we use the xmlhttprequest library to make the http request to receive data:
 - var xmlHttp = new XMLHttpRequest();
 - xmlHttp.open("GET", url, false);	//url is the same from the wdk.searchEntities we did earlier
 - xmlHttp.send(null);

Now the returned data can be retrieved via:
 - xmlHttp.responseText;

Copy the following into a .js file and try to run it to see if things are working:
 - const wdk = require('wikidata-sdk');
 - var XMLHttpRequest = require('xmlhttprequest').XMLHttpRequest;
 - const url = wdk.searchEntities('Ingmar Bergman');
 - var xmlHttp = new XMLHttpRequest();
 - xmlHttp.open("GET", url, false);
 - xmlHttp.send(null);
 - console.log(url);
 - console.log(xmlHttp.responseText);

Your console should produce:
 - https://www.wikidata.org/w/api.php?action=wbsearchentities&search=Ingmar%20Bergman&language=en&limit=20&continue=&format=json&uselang=en&type=item
 - {"searchinfo":{"search":"Ingmar Bergman"},"search":[{"repository":"","id":"Q7546","concepturi":"http://www.wikidata.org/entity/Q7546","title":"Q7546","pageid":8783,"url":"//www.wikidata.org/wiki/Q7546","label":"Ingmar Bergman","description":"Swedish filmmaker","match":{"type":"label","language":"en","text":"Ingmar Bergman"}},{"repository":"","id":"Q47509763","concepturi":"http://www.wikidata.org/entity/Q47509763","title":"Q47509763","pageid":48553004,"url":"//www.wikidata.org/wiki/Q47509763","label":"Ingmar Bergman","description":"painting by Boris Chaliapin","match":{"type":"label","language":"en","text":"Ingmar Bergman"}},{"repository":"","id":"Q3347313","concepturi":"http://www.wikidata.org/entity/Q3347313","title":"Q3347313","pageid":3190821,"url":"//www.wikidata.org/wiki/Q3347313","label":"Ingmar Bergman filmography","description":"Wikimedia list article","match":{"type":"label","language":"en","text":"Ingmar Bergman filmography"}},{"repository":"","id":"Q6032813","concepturi":"http://www.wikidata.org/entity/Q6032813","title":"Q6032813","pageid":5816171,"url":"//www.wikidata.org/wiki/Q6032813","label":"Ingmar Bergman Makes a Movie","description":"1962 film by Vilgot Sj\u00f6man","match":{"type":"label","language":"en","text":"Ingmar Bergman Makes a Movie"}},{"repository":"","id":"Q10535566","concepturi":"http://www.wikidata.org/entity/Q10535566","title":"Q10535566","pageid":11828073,"url":"//www.wikidata.org/wiki/Q10535566","label":"Ingmar Bergman Award","match":{"type":"label","language":"en","text":"Ingmar Bergman Award"}},{"repository":"","id":"Q17610553","concepturi":"http://www.wikidata.org/entity/Q17610553","title":"Q17610553","pageid":19202141,"url":"//www.wikidata.org/wiki/Q17610553","label":"Ingmar Bergman dies at age 89","description":"Wikinews article","match":{"type":"label","language":"en","text":"Ingmar Bergman dies at age 89"}},{"repository":"","id":"Q15616332","concepturi":"http://www.wikidata.org/entity/Q15616332","title":"Q15616332","pageid":17254860,"url":"//www.wikidata.org/wiki/Q15616332","label":"Ingmar Bergman archive","description":"Memory of the World inscription, submitted by Sweden, added in 2007","match":{"type":"label","language":"en","text":"Ingmar Bergman archive"}},{"repository":"","id":"Q59725709","concepturi":"http://www.wikidata.org/entity/Q59725709","title":"Q59725709","pageid":59619168,"url":"//www.wikidata.org/wiki/Q59725709","label":"Ingmar Bergman's Cinema","description":"2018 film directed by Ingmar Bergman","match":{"type":"label","language":"en","text":"Ingmar Bergman's Cinema"}},{"repository":"","id":"Q16969329","concepturi":"http://www.wikidata.org/entity/Q16969329","title":"Q16969329","pageid":18573097,"url":"//www.wikidata.org/wiki/Q16969329","label":"Ingmar Bergman bibliography","match":{"type":"label","language":"en","text":"Ingmar Bergman bibliography"}},{"repository":"","id":"Q1663075","concepturi":"http://www.wikidata.org/entity/Q1663075","title":"Q1663075","pageid":1596688,"url":"//www.wikidata.org/wiki/Q1663075","label":"Ingmar-Bergman-Stiftung","match":{"type":"label","language":"fr","text":"Ingmar-Bergman-Stiftung"}},{"repository":"","id":"Q10535565","concepturi":"http://www.wikidata.org/entity/Q10535565","title":"Q10535565","pageid":11828072,"url":"//www.wikidata.org/wiki/Q10535565","label":"Ingmar Bergman International Theatre Festival","match":{"type":"label","language":"sv","text":"Ingmar Bergman International Theatre Festival"}},{"repository":"","id":"Q55349322","concepturi":"http://www.wikidata.org/entity/Q55349322","title":"Q55349322","pageid":55381907,"url":"//www.wikidata.org/wiki/Q55349322","label":"Ingmar Bergman: Over Waarheid & Leugen","description":"exhibition","match":{"type":"label","language":"nl","text":"Ingmar Bergman: Over Waarheid & Leugen"}},{"repository":"","id":"Q56239576","concepturi":"http://www.wikidata.org/entity/Q56239576","title":"Q56239576","pageid":56179086,"url":"//www.wikidata.org/wiki/Q56239576","label":"Ingmar Bergman - Herr der D\u00e4monen","description":"2018 film directed by Henrike Sandner","match":{"type":"label","language":"de","text":"Ingmar Bergman - Herr der D\u00e4monen"}},{"repository":"","id":"Q43224072","concepturi":"http://www.wikidata.org/entity/Q43224072","title":"Q43224072","pageid":44454884,"url":"//www.wikidata.org/wiki/Q43224072","label":"Ingmar Bergman, f\u00f6dd 1918","description":"painting by Birgit Broms","match":{"type":"label","language":"sv","text":"Ingmar Bergman, f\u00f6dd 1918"}}],"success":1}

References for further information on this:
 - http://speakingjs.com/es5/ch01.html				//General Javascript knowledge
 - https://www.npmjs.com/package/xmlhttprequest			//xmlhttprequest npm package
 - https://stackoverflow.com/questions/247483/http-get-request-in-javascript	//making an http request
 - https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial		//Formatting wikidata SPARQL query
 - https://github.com/maxlath/wikidata-sdk#wikidata-api		//wikidata-sdk github source with some instruction
 - https://github.com/maxlath/wikidata-edit        //wikidata-edit GitHub source for editing database via SPARUL

More information on generating URL SPARQL requests is available to narrow the returned results, can also allegedly produce .json files. This comes from the API of the wikidata-sdk GitHub package.

Check wikidata-edit for more info on adding/deleting/editing in the database.
