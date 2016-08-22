PokeRoadie will grind the world for you, harvesting pokestops/pokemon at each <i>Global Destination</i> for <i>x</i> minutes. Keep in mind that when the last destination completes, it will cycle back to the first. Plan your route accordingly. To enable this feature, you must do two things:<br/><br/>

<h3>Enable It</h3>
<b>Edit Configs\Settings.xml</b><br/>
Enable <i>Global Destinations</i> by setting the <b>DestinationsEnabled</b> value to <i>true</i> in the in this file. The time spent at each destination can be configured by setting the <b>MinutesPerDestination</b> value in the here as well.  <br/><br/>

<h3>Tell It Where to Go</h3>
<b>Edit Configs\DestinationCoords.ini</b><br/>
Each destination line should be in the following format:<br/>

<b>latitude:longitude:altitude:name</b><br/><br/>
For example, the following contents would lead you on a tour of Southern California:<br/><br/>
34.0114062:-118.495009:18.82:California, Santa Monica Beach<br/>
33.9852255:-118.4716024:18.31:California, Venice Beach<br/>
33.9799683:-118.4615049:17.35:California, Marina Del Ray<br/>
33.7667375:-118.193248:16.9:California, Long Beach<br/>
33.7440859:-118.1072774:15.94:California, Seal Beach<br/>
33.6570156:-118.0024499:18.36:California, Hunnington Beach<br/>
33.6147486:-117.9322158:16.6:California, Newport Beach<br/>
33.8120962:-117.9211629:17:California, Disneyland<br/>
33.957283:-117.3945371:15.75:California, Riverside Plaza<br/>
33.8252865:-116.5361597:14.25:California, Palm Springs<br/>
34.4759205:-114.3530481:14.75:California, Lake Havasu<br/>
<br/><br/>