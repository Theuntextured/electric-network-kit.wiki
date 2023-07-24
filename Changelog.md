# V 5.0.4
_24th July 2023_
* Fixed a bug where changing the power generated to a lower value would not update consumers to consume less
* Added a keybind (R) to toggle debug mode
* Added a built demo to the [code](https://github.com/Theuntextured/electric-network-kit) page.

# V 5.0.3
_14th April 2023_
* Overhauled the method of energy transfer
* Producers no longer use tick
* Actors are no longer required to use tick to generate or consume power
* Power level updates are handled by an event dispatcher and an event
* Connection points no longer store energy
* Producing and consuming energy is now handled by a single variable rather than having to create a function
* Added a function to change the power level of a component
* Adjusted debug mode to the new changes
* Added the ability to toggle debug mode during runtime using a button in the details panel
* The save system will no longer save any data about the connectors since there is no more data to save
* (Content Example) Power generation and consumption for the content examples have been changed

# V 5.0.2 
_5th March 2023_
* Added maximum transfer rate
* Added save and loading system
* Added simplified power loss (resistance) simulation
* Added debug mode
* (Content Example) Updated spotlight's lamp material to change it's emissive color depending on the lamp's power

# V 5.0.1 
_3rd March 2023_
* Minor bug fixes.
* Released on Unreal Marketplace