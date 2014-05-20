* importSpec(data)
 * Given the JSON version of a project object, imports the spec

* uploadFile(newthis, acceptedExtension, form, url, type, successFunc, errorFunc)
 * Uploads file given the jQuery object that holds the file, the accepted extension (e.g. "spec"), the form element that wraps the file, the url to send the file to, the type of request (e.g. "POST"), and the success and error callbacks

* clickAdd(selectList, selectMap, removeButton, promptText, nameText, htmlLeft, htmlRight)
 * Takes the ul element to add to, the map that holds the props, the button that does remove for these props, the text to prompt the user upon input, the placeholer name of the prop (e.g. "sensor"), and the html that will go to the left and right of the name

* addProp(name, selectMap, selectList, htmlLeft, htmlRight, removeButton)
 * Adds the prop given the name, the map that holds the props, the ul that holds them, the html to the left and right of the name, and the button that removes these props

* clickRemove(_t, selectList, selectMap)
 * Takes in the jQuery object of the remove button, and the respective ul and map that hold the props that this button removes

* clickSelectListLi(ev, selectList)
 * Takes in an event and the ul that was clicked

* createRegionsFromJSON(theList)
 * Adds all the regions from a JSON list

* createRegion(name)
 * Creates region element, binds the event handler, and adds to ul

* createJSONForSpec()
 * Creates and returns the json that holds all spec information