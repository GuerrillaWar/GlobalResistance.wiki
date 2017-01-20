# Economic Model

All strategy assets have an collection of upkeep requirements. The upkeep is paid periodically, and if any payments are missed, an upkeep penalty is suffered by the strategy asset. Upkeep penalties vary, but can increase in intensity the longer upkeep remains unpaid. Returning to stability only requires a single upkeep payment.

Strategy assets have production capabilities, that require inputs, have outputs, and a production time. Inputs must be paid before the production cycle can be run.

Inputs and upkeep requirements are paid from a strategy assets inventory. The inventory contains all items owned by that strategy asset. The inventory capacity is conditional based on it’s structure and unit count, and depends on the specifics of that type of strategy asset. For example, a squad strategy asset derives it’s inventory capacity based on the amount of troops within it, and whether they’re using a vehicle.

Some Strategy Assets can support structures, which also have their own upkeep and production properties. They can also contribute to inventory capacity.

Strategy Assets have squad capacity, which determines how many units can be maintained on site. They also can use some of that squad capacity for PoWs captured during tactical engagements.



# Region AI Commander

The Region AI is concerned with the local strategic footing. It determines what resources are required where, and how pressing the need is. All things being equal, a regional commander should maintain a stable region without issue unless pressure is applied forcing it to prioritise.

The Region AI is concerned with the following goals within the region:

- Maintaining the Stability of Cities
- Defending from Sabotage and Theft
- Protecting Secret Assets from Detection
- Detecting Resistance Assets
- Contributing to the Avatar Project

To fulfil these goals the Region AI assesses the region to break it down into a series of actionable processes.

## Economic

Supply Upkeep Request - A facility/city requires some supplies to ensure it doesn’t miss upkeep. This is triggered by reaching a threshold of minimum urgency, ie (6 weeks of runway), and grows in urgency as the runway diminishes.

Supply Production Request - A facility/city requires some supplies to maintain production speed.

Inventory Suplus - A facility/city has an excess of something it produces, that is available to be dispatched. 

## Military

Garrison Shortage - A facility/city is inadequately protected based on the current level of resistance activity.

Garrison Surplus - A facility/city is overprotected based on the current level of resistance activity (or is nearing its unit cap while also producing).

Patrol Shortage - The region lacks troop coverage to protect/hunt for Resistance/XCOM Troops based on the current XCOM/Resistance Activity.

Patrol Surplus - The regions patrolling troops are not finding enemies and are over-provisioned based on XCOM/Resistance Activity.


## Intelligence

Local Intel Shortage - A city with growing Resistance support has inadequate Intel coverage. 

Regional Intel Shortage - A region has inadequate Intel coverage based on the level of Resistance Activity.

Inability to Interrogate - A strategy asset has captured PoWs which are not able to be interrogated. Requesting units capable of breaking their will.




# Global AI Commander

The Global AI is concerned with the global strategic status. The Region AI distills it’s understanding of the region into a few key metrics, which the Global AI Commander can use to make it’s larger scale decisions.

The Global AI is concerned with:

- Maintaining control of regions
- Gathering Critical Intel to destroy or limit the resistance
- Not allowing the Resistance to gain a stable power base
- Building up a powerful world controlling conventional army supported by Avatar intelligence gathering.
