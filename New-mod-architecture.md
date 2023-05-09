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

### Usage examples by Firaxis

**CivicsChooser**

```
-- MAIN FILE
-- Include self contained additional tabs
g_ExtraIconData = {};
include("CivicsTreeIconLoader_", true);

-- EACH INCLUDE
g_ExtraIconData["MODIFIER_PLAYER_GRANT_INFLUENCE_TOKEN"] = {
  IM = InstanceManager:new( "CivicUnlockNumberedInstance", "Top"),
  Initialize = function(self:table, rootControl:table, itemData:table)
    -- code
  end,
  Reset = function(self) self.IM:ResetInstances(); end,
  Destroy = function(self) self.IM:DestroyInstances(); end
};

-- USAGE IN THE MAIN FILE
for _,iconData in pairs(g_ExtraIconData) do
  iconData:Reset();
end

```

**DiplomacyDealView**


```
-- This wildcard include will include all loaded files beginning with "DiplomacyDealView_"
-- This method replaces the uses of include("DiplomacyDealView") in files that want to override
-- functions from this file. If you're implementing a new "DiplomacyDealView_" file DO NOT include this file.
include("DiplomacyDealView_", true);
Initialize();
```
