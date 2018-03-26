* allowed_file(filename)
  * Takes in a filename (e.g. "spec.spec")
  * Returns True or False depending on whether this filename is allowed or not

* deleteOldFiles()
  * Deletes all uploaded files older than 5 hours

* createSession()
  * Creates a session for the current user if one does not already exist

* createRFI()
  * Creates a region file interface and returns it

* uploadRegions()
  * **Route:** '/simulator/uploadRegions', '/specEditor/uploadRegions'
  * **Type:** 'POST'
  * Returns a list of regions given a .regions file

### Simulator
* loadSimulator()
  * **Route:** '/'
  * Renders the simulator template

### Spec Editor

* loadSpecEditor()
  * **Route:** '/specEditor'
  * Renders the spec editor template

* createSpec(dict)
  * Creates a spec file from request.args dict

* saveSpec()
  * **Route:** '/specEditor/saveSpec'
  * **Type:** 'GET', 'POST'
  * Sends the currently stored spec to the user

* compileSpec()
  * **Route:** '/specEditor/compileSpec'
  * **Type:** 'GET'
  * Compiles the currently stored project and returns compiler log

* saveAut()
  * **Route:** '/specEditor/saveAut'
  * Sends the currently stored aut to the user

* saveLTL()
  * **Route:** '/specEditor/saveLTL'
  * Sends the currently stored ltl to the user

* saveSMV()
  * **Route:** '/specEditor/saveSMV'
  * Sends the currently stored smv to the user

* saveDecomposed()
  * **Route:** '/specEditor/saveDecomposed'
  * Sends the currently stored decomposed regions to the user

* saveZip()
  * **Route:** '/specEditor/saveZip'
  * Sends the currently stored zip file to the user

* specEditorImportSpec()
  * **Route:** '/specEditor/importSpec'
  * **Type:** 'POST'
  * Returns data that specifies what to place into the spec editor

### Region Editor
* loadRegionEditor()
  * **Route:** '/regionEditor'
  * Renders the region editor template