* [improve mediawiki engine](https://fr.wikipedia.org/w/api.php?action=query&list=search&srsearch=houe&srprop=snippet&srlimit=10) and [mediawiki parser](http://bazaar.launchpad.net/~benji2/wikipediadumpreader/trunk/view/head:/dumpReader.py)
* dailymotion engine : raw HTML tags in search results
* display more from duckduckgo api : related topic, instant answer ... 
* opensearch with mobile version of FF : doesn't work when a selection.
* Note : / and /index.php are considered as two different pages.
* yahoo engine : -yahoo nl.bitwalker.useragentutils.UserAgent , the link to http://code.google.com/p/user-agent-utils/source/browse/trunk/... gives a 404 error. The xpath should be used : .//h3/a/@href 
** Problem : There is a yahoo redirection
** Second problem : there is no result when used from a mobile phone (the html result is different for a mobile phone) 
