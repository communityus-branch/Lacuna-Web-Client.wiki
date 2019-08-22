How to create a building like a Shipyard:
https://github.com/communityus-branch/Lacuna-Web-Client/wiki/Shipyard-Files

```

From higher level to lower level:

Planet Map:
app/js-yui/mapPlanet.js

Windows, lists, buildings and tabs:
app/js/components/window/shipyard.jsx
app/js/components/window/genericBuilding.jsx
app/js/components/window/building/standardTabs.jsx

For fleet like features:
app/js/components/window/shipyard/buildFleet.jsx
app/js/components/window/shipyard/buildFleetItem.jsx

Production:
app/js/components/window/building/productionTab.jsx

Resources:
app/js/components/window/building/resourceLine.jsx
app/js/components/window/shipyard/resourceAttribute.jsx
app/js/components/window/shipyard/resourceLine.jsx

Actions:
app/js/actions/rpc/shipyard.js

Stores:
app/js/stores/rpc/empire/boosts.js

Queues:
app/js/stores/rpc/shipyard/buildQueue.js

dao: (what does that mean?)
app/js/dao.js
app/js/dao/shipyard.js

```