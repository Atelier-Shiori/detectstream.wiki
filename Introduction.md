#What is detectstream
Detectstream is a command line program utility for OS X that takes all the URLs and titles from open windows and tabs and detect Anime being stream on legal streaming sites and spit out the series title and episode. It works like this:
* Check to see if Safari, Webkit, Omniweb, Roccat Browser or Chrome is open. If there are any open windows and tabs, it will take the title and URL. Using regular expressions, it will check if it's a streaming site. If so, it's added to a temporary array. If not, it's ignored.
* Next, it goes through another round of regular expressions, but this time it's specific to a specific streaming site. Each streaming site will have a separate set of patterns. If the information is valid, it will be put in the final array. For site that requires scraping, it will find the information necessary by using regular expressions, parse it and add it to the final array.
* Lastly, the final array is put into a dictionary with a key called "result" and is outputted in JSON. If there is no windows or match, the output for result will come out as null.

Here are the example of the outputs from the currently working program:

`{"result":[{"browser":"Safari","title":"Sword Art Online II","season":0,"site":"daisuki","episode":1}]}`

This will be the output when there is no match:

`{"result":null}`

#What Sites do you Support?
**Supported Browsers:** Safari, Webkit, Omniweb, Roccat Browser and Google Chrome

* Sites work on all supported browsers: Crunchyroll, Daisuki, AnimeNewsNetwork, AnimeLab, Viz and Plex Media Server
* Sites work only in Safari, Webkit and Omniweb: Netflix

Note that detectstream is only meant for legal streaming sites. Plex is an exception since it's mostly used for personal use and some people might use it for centralized streaming.

#Is my browser supported?

As long it has Applescript capabilities and you can see the information for the tab and window, then yes. From my knowledge, Omniweb also have Applescript support along with Chromium (open source version of Chrome). However, Firefox and Opera does not have Applescript support or it's lacking and will not be supported.

Fluid (Site specific browser) will not be supported since I couldn't get scripting bridge working and that it generates a new bundle identifier when you create a new site specific browser. iCab is also not supported since the Applescript support it comes with does not provide easy access to title and URL. Firefox and Opera does not have Applescript support at all.

# Can this be ported to Snow Leopard?
Yes, but you would need to use a different regular expressions class since NSRegularExpressions only exist in Lion or later.

#May I use the regular expressions from this program?
Yes, but your resulting program must be open source. GPL or similar license.