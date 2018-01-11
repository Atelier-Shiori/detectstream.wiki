# What is detectstream
Detectstream is a command line program utility for OS X that takes all the URLs and titles from open windows and tabs and detect Anime being stream on legal streaming sites and spit out the series title and episode. It works like this:
* Check to see if Safari, Webkit, Omniweb, Roccat Browser or Chrome is open. If there are any open windows and tabs, it will take the title and URL. Using regular expressions, it will check if it's a streaming site. If so, it's added to a temporary array. If not, it's ignored.
* Next, it goes through another round of regular expressions, but this time it's specific to a specific streaming site. Each streaming site will have a separate set of patterns. If the information is valid, it will be put in the final array. For site that requires scraping, it will find the information necessary by using regular expressions, parse it and add it to the final array.
* Lastly, the final array is put into a dictionary with a key called "result" and is outputted in JSON. If there is no windows or match, the output for result will come out as null.

Note: For Netflix, it will use scraping with regular expressions to first get the episode ID (unique identifier that denotes an episode with the meta data) or in the URL. Then it will scrape for the JSON data encoded in Base64, decode it and then use that data to get the correct episode number. Season is determined by the enumeration integer.

Here are the example of the outputs from the currently working program with the browser watching an episode of Kill la Kill Episode 1 in Safari:

`{"result":[{"browser":"Safari","title":"Kill la Kill","season":1,"site":"netflix","episode":1, "type":"anime}]}`

For Manga, it will look like this:
`{"result":[{"browser":"Safari","title":"Tales of Wedding Rings","chapter":34,"site":"crunchyroll","type":"manga"}]}`

This will be the output when there is no match:

`{"result":null}`

#What Sites do you Support?
**Supported Browsers:** Safari, Safari Technology Preview, Webkit, Omniweb, Roccat Browser and Google Chrome

* Sites work on all supported browsers: Crunchyroll, Daisuki, AnimeNewsNetwork, AnimeLab, Viz, Wakanim, Plex Media Server, Netflix and Funimation
* Sites work only in Chrome and Safari: Viewster


Note that detectstream is only meant for legal streaming sites. Plex is an exception since it's mostly used for personal use and some people might use it for centralized streaming.

# Is my browser supported?

As long it has Applescript capabilities and you can see the information for the tab and window or execute javascript, then yes.

Fluid (Site specific browser) will not be supported since I couldn't get scripting bridge working and that it generates a new bundle identifier when you create a new site specific browser. iCab is also not supported since the Applescript support it comes with does not provide easy access to title and URL. Firefox and Opera does not have Applescript support at all.

# What streaming sites I can't support?
* Any Illegal Streaming Sites
* Animax UK - Does not provide episode number for all their titles when there is an episode title

# Can this be ported to Snow Leopard?
Yes, but you would need to use a different regular expressions class since NSRegularExpressions only exist in Lion or later.

# May I use the regular expressions from this program?
Yes, but your resulting program must be open source. GPL or similar license. For use in closed source applications without releasing source code for detect stream, a [paid license is required](https://software.ateliershiori.moe/product/detectstream-license/), but you are not bound to GPL, unless you distribute the source code.