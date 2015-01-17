#What is detectstream
Detectstream is a command line program utility for OS X that takes all the URLs and titles from open windows and tabs and detect Anime being stream on legal streaming sites and spit out the series title and episode. It works like this:
* Check to see if Safari or Chrome is open. If there are any open windows and tabs, it will take the title and URL and put it in a dictionary, which in turn goes into an array called pages.
* The Pages array is then check by a first round of regular expressions to see if the URL is a streaming site. IF there is a match, that dictionary entry will go to the matches array. If not, the entry is ignored.
* Next, it goes through another round of regular expressions, but this time it's specific to a specific streaming site. Each streaming site will have a separate set of patterns. If the information is valid, it will be put in the final array.
* Lastly, the final array is put into a dictionary with a key called "result" and is outputted in JSON. If there is no windows or match, the output for result will come out as null.

Here are the example of the outputs from the currently working program:

`{"result":[{"browser":"Safari","title":"Sword Art Online II","season":0,"site":"daisuki","episode":1}]}`

This will be the output when there is no match:

`{"result":null}`
#What Sites do you Support?

We currently support Crunchyroll, Daisuki, Viz, AnimeNewsNetwork and AnimeLab in Chrome and Safari. Sites that require DOM scraping will only work in Safari since Chrome does not provide access to the page's source code via Applescript. Sites that require Safari is Netflix.

#Is my browser supported?

As long it has Applescript capabilities and you can see the information for the tab and window, then yes. From my knowledge, Omniweb also have Applescript support along with Chromium (open source version of Chrome). However, Firefox and Opera does not have Applescript support or it's lacking and will not be supported.