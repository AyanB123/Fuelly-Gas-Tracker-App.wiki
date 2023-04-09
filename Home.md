# Welcome to the Fuelly-Gas-Tracker-App wiki!


## References for Design:

https://uxplanet.org/8-tips-for-dark-theme-design-8dfc2f8f7ab6

## Database Structure:

### General List Structure:
Users (collection)
> UserID (document)
> > Cars (collection)
> > > CarID (document)
> > > > UserCarFootPrint (map)
> > > >totalUserFuelCost (float)
> > > >totalUserCarbonFootprint (integer)
> > > >UserGasStationVisits (array of document references)

GasStationVisits (collection)
> GasStationVisitID (document)
> > gasStationName (string)
> > fillupTimestamp (timestamp)
> > fuelType (integer)
> > fuelFillupAmount (integer)
> > fuelPricePerLitre (float)
> > totalFuelCostOfVisit (float)
> > carbonFootprintEmission (integer)
> > visitLocation (string

### Rough Uml MockUp
![image](https://user-images.githubusercontent.com/75422121/230771096-075bb75a-5e0d-47e6-9d0a-198019154795.png)




