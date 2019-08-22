```
app/js/util.js

app/js/dao.js

app/js/dao/spacePort.js
app/js-yui/mapPlanet.js
app/js/actions/rpc/spacePort.js
app/js/components/window/shipyard.jsx
app/js/components/window/spaceport.jsx

app/js/dao/trade.js
app/js/dao/transporter.js

app/js/actions/rpc/trade.js
app/js/actions/rpc/transporter.js
app/js/components/window/trade.jsx
app/js/components/window/transporter.jsx

app/js/stores/rpc/shipyard/getBuildable.js

app/js/components/window/shipyard/buildButton.jsx
```
```
merge:
reboot on top of ka-web:

 rewrite app/js/actions/rpc/body.js (71%)
 delete mode 100644 index.html.docker
 delete mode 100644 app/js/actions/survey.js
 rename app/js/components/window/shipyard/{buildFleet.jsx => buildFleetTab.jsx} (95%)
 rename app/js/components/window/{shipyard/buildFleetItem.jsx => planetPanel/myFleetTab/item.jsx} (93%)
 rename app/js/components/window/shipyard/{buildButton.jsx => buildFleet/button.jsx} (100%)

Create:
app/js/components/countdownTimer.jsx
app/js/components/window/planetPanel.jsx
app/js/components/window/planetPanel/line.jsx
app/js/components/window/planetPanel/planetDetails.jsx
app/js/components/window/planetPanel/planetDetailsTab.jsx
app/js/components/window/planetPanel/planetOre.jsx
app/js/components/window/shipyard/buildFleet/item.jsx
app/js/components/window/shipyard/buildQueue/item.jsx
app/js/components/window/shipyard/buildQueue/subsidizeButton.jsx
app/js/components/window/shipyard/buildQueueTab.jsx
app/js/components/window/spacePort/ownFleets/item.jsx
app/js/components/window/spacePort/ownFleetsTab.jsx
app/js/components/window/starPanel.jsx
app/js/components/window/survey.jsx
app/js/dao/body.js
app/js/stores/rpc/body/getBodyStatus.js
app/js/stores/rpc/spacePort/viewAllFleets.js
app/js/stores/rpc/survey.js
connect_tle_client.sh
```