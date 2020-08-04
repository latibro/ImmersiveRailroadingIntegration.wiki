# Generic Objects

## Position
* getDimension() : number -- Gets dimension Id 
** Not sure if this is needed
* getX() : number -- Gets X cords
* getY() : number -- Gets Y cords
* getZ() : number -- Gets Z cords

# Track Augments

## Augment
* getUUID() : number
* getAugmentType() : string
** Not sure of the naming of the types
* getPosition() : Position
* getRollingStock() : RollingStock or nil
** Don't know if the future could bring augments that would not have stock above it
** Maybe your would have augments that should not be able to get details of the stock?

# Rolling Stock

## RollingStock
* getUUID() : string
* getRollingStockType() : string
** Not sure of the naming of the types, and maybe it should be able to be multiple types, like a locomotive and passenger car in one stock
** Maybe this should not be there, as it would just be a shortcut to definitions.type
* getDefinitions() : RollingStockDefinitions
* getTrain() : Train

## Locomotive
Extends RollingStock
* getControls() : LocomotiveControls
* getInstruments() : LocomotiveInstruments

# Coupled Rolling Stock

## Train
* getRollingStockList() : array<RollingStock>
* getConsist() : Consist
* getDefinitions() : TrainDefinitions

## Consist
* getTrain() : Train
* getLocomotiveList() : array<Locomotive>
* getControls() : ConsistControls
* getInstruments() : ConsistInstruments
* getDefinitions() : ConsistDefinitions

# Definitions

## RollingStockDefinitions
## LocomotiveDefinitions
## TrainsDefinitions
## ConsistDefinitions

# Controls

## LocomotiveControls
## ConsistControls

# Instruments

## LocomotiveInstruments
## ConsistInstruments

