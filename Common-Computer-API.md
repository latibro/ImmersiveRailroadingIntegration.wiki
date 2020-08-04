# Generic Objects

## Position
* getDimension() : number -- Gets dimension Id 
    * Not sure if this is needed
* getX() : number -- Gets X cords
* getY() : number -- Gets Y cords
* getZ() : number -- Gets Z cords

# Rolling Stock

## Generic Rolling Stock (RollingStock)
* getUUID() : string
* getRollingStockType() : string
    * Not sure of the naming of the types, and maybe it should be able to be multiple types, like a locomotive and passenger car in one stock
    * Maybe this should not be there, as it would just be a shortcut to definitions.type
* getDefinitions() : RollingStockDefinitions
* getTrain() : Train

## Locomotive
Extends RollingStock
* getControls() : LocomotiveControls
* getInstruments() : LocomotiveInstruments

# Coupled Rolling Stock

## Train
* getRollingStockCount() : number
* getRollingStock(number) : RollingStock
* getRollingStockList() : array<RollingStock>
* getConsist() : Consist
* getDefinitions() : TrainDefinitions

## Consist
* getTrain() : Train
* getLocomotiveCount() : number
* getLocomotive(number) : Locomotive
* getLocomotiveList() : array<Locomotive>
* getControls() : ConsistControls
* getInstruments() : ConsistInstruments
* getDefinitions() : ConsistDefinitions

# Definitions

## Generic Rolling Stock Definitions (RollingStockDefinitions)
## Generic Locomotive Definitions (LocomotiveDefinitions)
## Steam Locomotive
## Diesel Locomotive
## Hand Car
## Passenger Car
## Generic Freight Car
## Tank Car
## Goods Car

## Train Definitions (TrainDefinitions)
## Consist Definitions (ConsistDefinitions)

# Controls

## LocomotiveControls
* getThrottleLevel() : number
* setThrottleLevel(level : number)
* getBrakeLevel() : number
* setBrakeLevel(level : number)
* soundHorn([seconds : number])
* stopHorn()
* ringBell([seconds : number])
* stopBell()
* getIgnitionState() : boolean
* setIgnitionState(state : boolean)
* deadman switch on/off ?

## ConsistControls

# Instruments

## LocomotiveInstruments
* temperature
* pressure
* fuel level
* speed (km/h)
* direction (compas)
* position (gps)

## ConsistInstruments

# Track Augments

## Generic Track Augment (TrackAugment)
* getUUID() : number
* getTrackAugmentType() : string
    * Not sure of the naming of the types
* getPosition() : Position
* getRollingStock() : RollingStock or nil
    * Don't know if the future could bring augments that would not have stock above it
    * Maybe your would have augments that should not be able to get details of the stock?
* maybe track info

## Rolling Stock Detector Augment
## Rolling Stock Control Augment
## Item loader/unloader Augment
Adding computer API
## Fluid loader/unloader Augment
Adding computer API
## Speed Retarder Augment
Adding computer API
## Balise augment
New augment to transmit info to passing stock

## Relay Boxes

# Generic Relay Box
* getUUID() : number
* getRelayBoxType() : string
    * Not sure of the naming of the types
* getPosition() : Position

# Rolling Stock Relay Box
Replacement for the remote card, but may connect to any stock
Extends generic relay box
* getRollingStock() : RollingStock or nil
    * Rolling stock might be out of range

