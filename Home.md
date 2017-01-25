# Activity Stream Architecture
![Architecture](https://www.gliffy.com/go/share/image/sn8patsvxad2ij3pb17k.png?utm_medium=live-embed&utm_source=custom)

Activity Stream is a [Firefox add-on](https://developer.mozilla.org/en-US/Add-ons/SDK) implemented using the [Addon SDK](https://developer.mozilla.org/en-US/Add-ons/SDK) to replace the about:newtab page in Firefox.  

The Activity Stream [content process(es)](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts) are implemented using JavaScript and the [React UI Framework](https://facebook.github.io/react/), and is therefore very similar to a 'normal' JS based web application.  Firefox [Electrolysis](https://wiki.mozilla.org/Electrolysis) may create multiple content processes for any given session so that separate Firefox newtab pages running Activity Stream may be in separate processes.

The Activity Stream content processes uses [message passing](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/Content_Scripts#Communicating_with_the_add-on) to communicate with Activity Stream's [add-on process](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/Two_Types_of_Scripts#Add-on_Code).

The Activity Stream add-on process is responsible for interfacing with underlying Firefox data and sub-systems, as well as providing the core functionality of the add-on.  It contains several sub-systems.  The [PlacesProvider](https://github.com/mozilla/activity-stream/blob/master/addon/PlacesProvider.js) queries the [Places Database](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Places/Database) in order to fetch and format user's history and bookmarks.  The [PreviewProvider](https://github.com/mozilla/activity-stream/blob/master/addon/PreviewProvider.js) processes web sites the user visits to gather and store site summary data.  The [SearchProvider](https://github.com/mozilla/activity-stream/blob/master/addon/SearchProvider.js) interfaces to Firefox search sub-systems to support the Search interface.  The [Recommender](https://github.com/mozilla/activity-stream/tree/master/common/recommender) implements an algorithm to surface the most relevant 'highlights' of your history and bookmarks.

To facilitate sharing state across open tabs within the browser, the Activity Stream add-on uses a [Page Worker](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/page-worker) mechanism to perform various (possibly expensive) tasks which store results in [local storage](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/storage/local).  This allows multiple open tabs to share the same Activity Stream resources and gives a single point of update.


