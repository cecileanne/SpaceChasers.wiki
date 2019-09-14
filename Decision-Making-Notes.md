WHY MATERIALIZE
* cleaner, more modern
* written very intuitively
* their pages/documentation are clear
* materialize is easy since we’re used to google products
* has a date picker
* has a boolean isOpen to turn features on and off

Font Choices:
* Title - monoton - it's fun
* Headers - gruppo - elegant smooth yet boxy
* Regular text - default looks good
* NO: orbitron - too video gamey

Deciding how to choose recommended locations and how to incorporate into the script.
The question since we didn't have an API, was do we manually create an array of objects with lat/long values. 
* More here: https://github.com/cecileanne/Project1/wiki/Potential-New-Logic-for-script
* List used for determining our end points - https://darksitefinder.com/dark-sites/list-of-dark-sites/
* Map of those end points - https://darksitefinder.com/maps/world.html#4/39.00/-98.00
* Official association site https://www.darksky.org/our-work/conservation/idsp/finder/
* https://www.darksky.org/our-work/conservation/idsp/parks/
* https://www.darksky.org/our-work/conservation/idsp/sanctuaries/

Decided not to calculate reachability because using: https://openrouteservice.org/dev/#/api-docs/v2/isochrones/{profile}/post becomes difficult because you have to decide if a user's starting point in in the polygon but that is tougher math than we can handle right now. Instead, we will let the user decide if they can make it or not from the list of places.


