## New mod architecture

### General ideas

* Split the code into separate files, one for each tab
* Standardize the flow
* Minimize the data reading, implement late data fetch

### Overview of the current process

* Initialize - called only once to init the mod, tab-specific UI stuff and reading static DB data should be here; triggered when the lua script is executed is loaded and executed for the 1st time

* LateInitialize - called only once to init the context; triggered by ContextPtr:SetInitHandler; tab creation is here (AddTabSection) - needs View functions to exist

* ViewX - main function to show the data (ViewYieldsPage, ViewResourcesPage, ViewCityStatusPage, ViewDealsPage, etc.)

* UpdateX - update the data (UpdateMinorData, UpdatePolicyData, also GetData)
GetData - biggest, most complex function to read all data, inc. AppendXP2CityData - called by Open()

* Open - entry event to show the report; it queues popup, reads ALL DATA, and calls SelectTab which in turns calls populateCallback - a proper ViewX function

* Close - single exit point, dequeues the popup

### Main changes

* Data dirty flag - set to true when closing the window, then when showing the data used to determine if Update is needed

* Cut into pieces GetData function, also don't use "CitySupport" include
