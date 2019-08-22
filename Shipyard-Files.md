1.) From `data access object` (dao) we dream up a `shipyard` and make it from the "clay" that is the `generic building`:
```
app/js/dao.js
app/js/dao/shipyard.js
app/js/actions/rpc/shipyard.js
app/js/components/window/shipyard.jsx
app/js/components/window/genericBuilding.jsx
```
Outside the > window we can see the work begins on our shipyard. Yay! 
2.) To our ship building idea we add _tabs_ and **resource** them for our users to experience via > windows:
```
app/js/components/window/building/standardTabs.jsx
app/js/components/window/building/productionTab.jsx
app/js/components/window/building/resourceLine.jsx
```
Each resource has different attributes, and we need to know what is what so we make our ships with the best materials.
3.) Itemized fleets and line up the resources to make our idea come to life!
```
app/js/components/window/shipyard/buildFleet.jsx
app/js/components/window/shipyard/resourceLine.jsx
app/js/components/window/shipyard/buildFleetItem.jsx
app/js/components/window/shipyard/resourceAttribute.jsx
```
Now our idea is done.
4.) Bonus. Allow us to boost production and add things to queues.
```
app/js/stores/rpc/shipyard/buildQueue.js
app/js/stores/rpc/empire/boosts.js
app/js-yui/mapPlanet.js
```
And of course add it to the map!

https://github.com/communityus-private/ka-web/wiki/subpage