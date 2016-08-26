PokeRoadie is vastly configurable. The advanced features can currently be accessed through a series of configuration files. The following files can all be found in the </b>"Configs" directory</b> where you put the application.

---

<h2>Settings.xml</h2>
The primary settings file where most configuration will be done. In a few cases, like <a href="https://github.com/disdain13/PokeRoadie/wiki/Global-Destinations" title="read about this kewl feature">Global Destinations</a> and Recycling, you will go into other files.<br/><br/>


 - <b>AuthType</b><br/>The type of login authentication for PokemonGo. Valid values are (default) <b>Google</b>, and <b>Ptc</b>.<br/><br/>

 - <b>Username</b><br/>Username for the account you want to login with. This is used for both Google and Ptc.<br/><br/>

 - <b>Password</b><br/>Password for the account you want to login with. This is used for both Google and Ptc.<br/><br/>

 - <b>DestinationsEnabled</b><br/>Specifies if <a href="https://github.com/disdain13/PokeRoadie/wiki/Global-Destinations" title="read about this kewl feature">Global Destinations</a> are active. Harvest pokestops/pokemon at each <i>Global Destination</i> defined in the <b>Configs\DestinationCoords.ini</b> file. Each <i>Global Destination</i> can be harvested for a configurable number of minutes, defined by the <b>MinutesPerDestination</b> setting.<br/><br/>
 
 - <b>MinutesPerDestination</b><br/>Only used if <b>DestinationsEnabled</b> setting is <i>true</i>. Specifies the number of minutes to explore each destination.<br/><br/>
 
 - <b>DestinationIndex</b><br/>The index number of the <i>Global Destination</i> the player is currently at.<br/><br/>

 - <b>WaitOnStart</b><br/>Sick of that pesky 15 second delay at the start of this program. That is what this little buddy is for.<br/><br/>

 - <b>CurrentLatitude</b><br/>The current latitude of the player.<br/><br/>

 - <b>CurrentLongitude</b><br/>The current longitude of the player.<br/><br/>

 - <b>CurrentAltitude</b><br/>The current altitude of the player.<br/><br/>

 - <b>MinSpeed</b><br/>The minimum speed (in kilometers per hour) your player will walk/drive when exploring a destination for pokestops and pokemon.<br/><br/>

 - <b>MaxSpeed</b><br/>The maximum speed (in kilometers per hour) your player will walk/drive when exploring a destination for pokestops and pokemon. Setting this above 80 usually results in pokemon fleeing during encounters.<br/><br/>

 - <b>MaxDistance</b><br/>The maximum radius in meters to explore around your current destination.<br/><br/>

 - <b>MaxDistanceForLongTravel</b><br/>The maximum distance in meters to travel in order to reach a pokestop or gym.<br/><br/>
 
 - <b>EnableSpeedAdjustment</b><br/>When enabled, the program will attempt to reduce travel time below the seconds specified in the <b>MaxSecondsBetweenStops</b> setting, by increasing the travel speed until it hits the value specified in the <b>MaxSpeed</b> setting.<br/><br/>

 - <b>EnableSpeedRandomizer</b><br/>When enabled, speed will be randomly adjusted up to 3kph. This provides a more realistic simulation.<br/><br/>

 - <b>MaxSecondsBetweenStops</b><br/>When a destination is going to take a while to get to, it helps to speed up. This setting gives it a number to shoot for. It is used with the <b>MinSpeed</b> and <b>MaxSpeed</b> settings, to calculate how fast to go.<br/><br/>

 - <b>MaxLocationAttempts</b><br/>When a location fails to respond this tells the bot how many times to re-try. Useful for soft-bans or already used up pokestops.<br/><br/>
 
 - <b>LongDistanceSpeed</b><br/>The speed at which the bot will travel when going long distance as specified in the MaxDistanceForLongTravel setting.<br/><br/>

 - <b>SpeedCurveDistance</b><br/>This setting specifies how much the bot will slow down when reaching a point of interest.<br/><br/>
 
 - <b>UseGPXPathing</b><br/>Switch this to TRUE to make the bot visit a number of destinations as specified in the GPXFILE.gpx found in the Configs folder.<br/><br/>

 - <b>GPXFile</b><br/>The name of the file in the Configs folder that contains the coordinates for the bot to travel if the UseGPXPathing setting is enabled.<br/><br/>
 
 - <b>EnableWandering</b><br/>Enable this when on remote locations to attempt to wander around in order to find more points of interest.<br/><br/>

 - <b>EvolvePokemon</b><br/>Enables automatic evolution of pokemon.<br/><br/>

 - <b>EvolvePriorityType</b><br/>Determines how to prioritize pokemon for evolution. The valid setting values are (default) <b>V</b> for <i>True Value</i>, <b>IV</b> for Perfection %, and <b>CP</b> for Combat Points.<br/><br/>

 - <b>EvolveAboveCp</b><br/>Will evolve pokemon above this Cp. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>EvolveAboveIV</b><br/>Will evolve pokemon above this Perfection %. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>EvolveAboveV</b><br/>Will evolve pokemon above this <i>True Value</i>. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>UsePokemonsToEvolveList</b><br/>Specifies if evolution is limited to only the pokemon types found in the <b>Configs\PokemonsToEvolveList.ini</b> file.<br/><br/>

 - <b>TransferPokemon</b><br/>Enable automatic transfers based on value specified by the <b>PriorityType</b> setting.<br/><br/>

 - <b>TransferPriorityType</b><br/>Determines how to prioritize pokemon for transfer. The valid setting values are (default) <b>V</b> for <i>True Value</i>, <b>IV</b> for Perfection %, and <b>CP</b> for Combat Points.<br/><br/>

 - <b>KeepDuplicateAmount</b><br/>The acceptable number of each species to keep based on value specified by the <b>PriorityType</b> setting. The default value is 2.<br/><br/>

 - <b>KeepAboveCP</b><br/>If a pokemon CP is => the value specified by this setting, it will NEVER be transferred.  Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>KeepAboveIV</b><br/>If a pokemon IV (Perfect %) is => the value specified by this setting, it will NEVER be transferred. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>KeepAboveV</b><br/>If a pokemon V (<i>True Value</i>) is => the value specified by this setting, it will NEVER be transferred. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>TransferBelowCp</b><br/>Will transfer <b>ALL</b> pokemon with a Cp <= the value specified. This does override all "Keep" settings. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>TransferBelowIV</b><br/>Will transfer <b>ALL</b> pokemon with a Perfect % <= the value specified. This does override all "Keep" settings. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>TransferBelowV</b><br/>Will transfer <b>ALL</b> pokemon with a <i>True Value</i> <= the value specified. This does override all "Keep" settings. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>TransferTrimFatCount</b><br/>The number of pokemon to automatically transfer if your pokemon inventory becomes full. The pokemon will be decided based on your <b>TransferPriorityType</b> setting. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>NotTransferPokemonsThatCanEvolve</b><br/>Set to <i>true</i> if you DON'T want to transfer pokemon that can evolve.<br/><br/>

 - <b>PowerUpPokemon</b><br/>Enables automatic power-up of pokemon.<br/><br/>

 - <b>PowerUpPriorityType</b><br/>Determines how to prioritize pokemon for power-up. The valid setting values are (default) <b>V</b> for <i>True Value</i>, <b>IV</b> for Perfection %, and <b>CP</b> for Combat Points.<br/><br/>

 - <b>PowerUpAboveCp</b><br/>Will power-up pokemon above this Cp. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>PowerUpAboveIV</b><br/>Will power-up pokemon above this Perfection %. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>PowerUpAboveV</b><br/>Will power-up pokemon above this <i>True Value</i>. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>MinStarDustForPowerUps</b><br/>Power-Ups will not occur unless this amount of stardust is reached.<br/><br/>

 - <b>MinCandyForPowerUps</b><br/>Power-Ups will not be available until this amount of pokemon type specific candy is collected.<br/><br/>

 - <b>MaxPowerUpsPerRound</b><br/>Specifies the total number of power-ups it can do per iteration. This allows players to power up their top X.<br/><br/>

 - <b>UsePokemonsToPowerUpList</b><br/>Specifies if power-up is limited to only the pokemon types found in the <b>Configs\PokemonsToPowerUpList.ini</b> file.<br/><br/>

 - <b>FavoritePokemon</b><br/>Enables automatic marking of pokemons as favorite.<br/><br/>
 
 - <b>FavoriteAboveCp</b><br/>Will favorite pokemon above this Cp. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>FavoriteAboveIV</b><br/>Will favorite pokemon above this Perfection %. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>FavoriteAboveV</b><br/>Will favorite pokemon above this <i>True Value</i>. Setting this value to 0 (default), will turn off this feature.<br/><br/>

 - <b>CatchPokemon</b><br/>Specifies if we should catch pokemon while traveling. Otherwise, only pokestops will be harvested.<br/><br/>

 - <b>MaxCatchSpeed</b><br/>Specifies the max max speed at which the bot will attempt to catch pokemon while traveling.<br/><br/>

 - <b>VisitPokestops</b><br/>Specifies if the bot should visit pokestops.<br/><br/>

 - <b>MoveWhenNoStops</b><br/>Specifies if the player should wait around for pokestops to refresh, or move on to another <i>Global Destination</i>. Only applies when <a href="https://github.com/disdain13/PokeRoadie/wiki/Global-Destinations" title="really though...">Global Destinations</a> are active<br/><br/>

 - <b>PrioritizeStopsWithLures</b><br/>Set to <i>true</i> to visit pokestops with lures first, and bounce between them a bit.<br/><br/>

 - <b>LoiteringActive</b><br/>If enabled the bot will stay at pokestops with lures in order to catch more pokemons.<br/><br/>

 - <b>VisitGyms</b><br/>Specifies if the bot should visit gyms.<br/><br/>

 - <b>AutoDeployAtTeamGyms</b><br/>If the bot comes across a gym for your team, which has room in it, it will automatically deploy your strongest pokemon to it. It is suggested you turn on <b>UseRevives</b> and <b>UsePotions</b> when you have this setting on. This way, if you are defeated, everything will be ok, and your pokemon can be redeployed. The <b>VisitGyms</b> setting must be true for this. Note: We will not be automating gym battles in any form. This may be the only gym related feature released, so it may not be worth the time of turning on <b>VisitGyms</b> setting. However, my argument for this single feature is that it is non-combative, and happens rarely. Through my testing, it would happen once or twice a day at most. In other words, we are not tipping the scales by filling an empty spot at the gym when we happen to come across one.<br/><br/>
 
 - <b>PokeBallBalancing</b><br/>If enabled, the bot will substitute a slightly better/worse ball based on inventory availability.<br/><br/>

 - <b>EnableHumanizedThrows</b><br/>If enabled, the bot will purposely be less accurate with throws.<br/><br/>

 - <b>ForceExcellentThrowOverCp</b><br/>Specify over which CP to force an excellent throw, thus increasing capture chance.<br/><br/>

 - <b>ForceExcellentThrowOverIV</b><br/>Specify over which IV to force an excellent throw, thus increasing capture chance.<br/><br/>

 - <b>ForceExcellentThrowOverV</b><br/>Specify over which V to force an excellent throw, thus increasing capture chance.<br/><br/>

 - <b>ForceGreatThrowOverCp</b><br/>Specify over which CP to force a great throw, thus increasing capture chance slightly.<br/><br/>

 - <b>ForceGreatThrowOverIV</b><br/>Specify over which IV to force a great throw, thus increasing capture chance slightly.<br/><br/>

 - <b>ForceGreatThrowOverV</b><br/>Specify over which V to force a great throw, thus increasing capture chance slightly.<br/><br/>

 - <b>ExcellentThrowChance</b><br/>The percentage at which the bot will perform excellent throws.<br/><br/>

 - <b>GreatThrowChance</b><br/>The percentage at which the bot will perform great throws.<br/><br/>

 - <b>NiceThrowChance</b><br/>The percentage at which the bot will perform nice throws.<br/><br/>

 - <b>CurveThrowChance</b><br/>The percentage at which the bot will perform curve throws.<br/><br/>

 - <b>UseLuckyEggs</b><br/>Specifies if a Lucky Egg should be used when automatically evolving pokemon.<br/><br/>

 - <b>UseIncense</b><br/>Specifies if Incense should be used automatically.<br/><br/>

 - <b>UseRevives</b><br/>Specifies if Revives should be used automatically.<br/><br/>

 - <b>UsePotions</b><br/>Specifies if Potions should be used automatically.<br/><br/>

 - <b>UseEggIncubators</b><br/>Specifies if eggs should be automatically loaded into incubators. It will select the best available incubator for each egg.<br/><br/>

 - <b>UsePokemonToNotCatchList</b><br/>Specifies if the <i>Configs\PokemonsNotToCatch.ini</i> file should be used to ignore specific pokemon. Pokemon listed in this file will be ignored during encounters.<br/><br/>
 
 - <b>DisplayRefreshMinutes</b><br/>The number of minutes between rendering the periodical statistics.<br/><br/>

 - <b>DisplayAggregateLog</b><br/>If enabled the log display will be aggregated.<br/><br/>
 
 - <b>DisplayAllPokemonInLog</b><br/>Display a complete pokemon list in periodacal statistics. <br/><br/>

 - <b>WaitOnStart</b><br/>Sick of that pesky 15 second delay at the start of this program. That is what this little buddy is for.<br/><br/>

 - <b>WaypointLatitude</b><br/>Display a complete pokemon list in periodacal statistics. <br/><br/>

 - <b>WaypointLongitude</b><br/>Display a complete pokemon list in periodacal statistics. <br/><br/>

 - <b>WaypointAltitude</b><br/>Display a complete pokemon list in periodacal statistics. <br/><br/>
 
 - <b>UseProxy</b><br/>If enabled the bot will run through a proxy server. <br/><br/>

 - <b>UseProxyHost</b><br/>The IP of the proxy server. <br/><br/>

 - <b>UseProxyPort</b><br/>The port of the proxy server. <br/><br/>

 - <b>UseProxyAuthentication</b><br/>Enable if the proxy server requires authentication. <br/><br/>

 - <b>UseProxyUsername</b><br/>Your proxy server username. <br/><br/>

 - <b>UseProxyPassword</b><br/>You guessed it. Your proxy server password. <br/><br/>

 - <b>RenamePokemon</b><br/>If enabled the bot will automatically rename pokemons. <br/><br/>

 - <b>RenameFormat</b><br/>If RenamePokemon is enabled this will specify the name format. <br/><br/>

 - <b>DevicePackageName</b><br/>This is the name of the mobile device you wish to emulate. The current available options are:
  lg-optimus-g<br/>
  nexus7gen2<br/>
  nexus7gen1<br/>
  htc10<br/>
  galaxy6<br/>
  galaxy-s5-gold<br/>
  lg-optimus-f6<br/>
  nexus-5x<br/>
  galaxy-s7-edge<br/>
  asus-zenfone2<br/>
  xperia-z5<br/>
  galaxy-s4<br/>
  nexus-6p<br/>
  sony-z3-compact<br/>
  lg-v10<br/>
  galaxy-tab3<br/>
  lg-g4<br/>
  nexus5<br/>
  xoom<br/>
  galaxy-note-edge<br/>
  amazon-fire-cm12<br/>
  nexus4-chroma<br/>
  melrose-s9<br/>
  yureka<br/>
  note3<br/>
  galaxy-tab-s84<br/><br/><hr>

 - <b>DeviceId</b><br/>Use this if you want to specify your own device id. <br/><br/>
  
 - <b>DisplayPokemonCount</b><br/>Set the number of pokemons to display at stats. <br/><br/>

 - <b>DisplayTopCandy</b><br/>Set the number of diffrent candy counts to display at stats. <br/><br/>

 - <b>MaxRunTimespan</b><br/>Set the maximum number of hours for a session to last. <br/><br/>

 - <b>MinBreakTimespan</b><br/>Set the minimum break between sessions. <br/><br/>

 - <b>MaxPokemonCatches</b><br/>Set a maximum number of pokemons to catch per session. Generally below 1,000 per day is considered safe. <br/><br/>

 - <b>MaxPokestopVisits</b><br/>Set a maximum number of pokestops to spin per session. Generally below 1,000 per day is considered safe. <br/><br/>

 - <b>MinDelay</b><br/>Specify the minimum delay per different action listed aiming to immitate human behavior. <br/><br/>

 - <b>MaxDelay</b><br/>Specify the maximum delay per different action listed aiming to immitate human behavior. <br/><br/>


<h2>ConfigItemList.ini</h2>
This file contains settings for automatic inventory management. While farming, your item inventory will grow out of control, and less important items will need to be discarded in order to make room for items you really want. This file specifies each item type in the game, and the maximum number to keep within your item inventory. If your inventory of a specific item goes above the specified amount, then anything in excess will be discarded. The default configuration for this file looks like this:<br/><br/>

ItemUnknown 0<br/>
ItemPokeBall 50<br/>
ItemGreatBall 75<br/>
ItemUltraBall 75<br/>
ItemMasterBall 100<br/>
ItemPotion 30<br/>
ItemSuperPotion 50<br/>
ItemHyperPotion 75<br/>
ItemMaxPotion 100<br/>
ItemRevive 25<br/>
ItemMaxRevive 50<br/>
ItemLuckyEgg 200<br/>
ItemIncenseOrdinary 100<br/>
ItemIncenseSpicy 100<br/>
ItemIncenseCool 100<br/>
ItemIncenseFloral 100<br/>
ItemTroyDisk 100<br/>
ItemXAttack 100<br/>
ItemXDefense 100<br/>
ItemXMiracle 100<br/>
ItemRazzBerry 50<br/>
ItemBlukBerry 10<br/>
ItemNanabBerry 10<br/>
ItemWeparBerry 30<br/>
ItemPinapBerry 30<br/>
ItemSpecialCamera 100<br/>
ItemIncubatorBasicUnlimited 100<br/>
ItemIncubatorBasic 100<br/>
ItemPokemonStorageUpgrade 100<br/>
ItemItemStorageUpgrade 100<br/><br/><hr>

<h2>DestinationCoords.ini</h2>
This file contains a list of coordinates for the bot to travel to under the <b>DestinationsEnabled</b> setting. The default list for this file looks like this:<br/><br/>

34.0114062:-118.495009:18.82:California, Santa Monica Beach<br/>
33.9852255:-118.4716024:18.31:California, Venice Beach<br/>
33.9799683:-118.4615049:17.35:California, Marina Del Ray<br/><br/><hr>

<h2>PokemonsNotToCatch.ini</h2>
This file contains a list for Pokemon to not be caught under the <b>UsePokemonToNotCatchList</b> setting. The default list for this file looks like this:<br/><br/>

Zubat<br/>
Pidgey<br/>
Rattata<br/><br/><hr>

<h2>PokemonsNotToTransfer.ini</h2>
This file contains a list for Pokemon to not be transferred under the <b>TransferPokemon</b> setting. The default list for this file looks like this:<br/><br/>

Aerodactyl<br/>
Alakazam<br/>
Arcanine<br/>
Charizard<br/>
Dragonite<br/>
Exeggutor<br/>
Farfetchd<br/>
Grimer<br/>
Gyarados<br/>
Kangaskhan<br/>
Magmar<br/>
Mew<br/>
Mewtwo<br/>
Moltres<br/>
MrMime<br/>
Raichu<br/>
Snorlax<br/>
Tauros<br/>
Victreebel<br/>
Zapdos<br/><br/><hr>

<h2>PokemonsToEvolve.ini</h2>
This file contains a list for Pokemon to evolve under the <b>UsePokemonsToEvolveList</b> setting. The default list for this file looks like this:<br/><br/>

Abra<br/>
Bellsprout<br/>
Charmander<br/>
Charmeleon<br/>
Dragonair<br/>
Dratini<br/>
Eevee<br/>
Exeggcute<br/>
Geodude<br/>
Graveler<br/>
Growlithe<br/>
Kadabra<br/>
Machoke<br/>
Machop<br/>
Magikarp<br/>
Pikachu<br/>
Poliwag<br/>
Poliwhirl<br/>
Rhyhorn<br/>
Weepinbell<br/><br/><hr>

<h2>PokemonsToPowerUp.ini</h2>
This file contains a list for Pokemon to power up under the <b>UsePokemonsToPowerUpList</b> setting. The default list for this file looks like this:<br/><br/>

Aerodactyl<br/>
Alakazam<br/>
Arcanine<br/>
Charizard<br/>
Dragonite<br/>
Exeggutor<br/>
Farfetchd<br/>
Grimer<br/>
Gyarados<br/>
Kangaskhan<br/>
Magmar<br/>
Mew<br/>
Mewtwo<br/>
Moltres<br/>
MrMime<br/>
Raichu<br/>
Snorlax<br/>
Tauros<br/>
Victreebel<br/>
Zapdos<br/>