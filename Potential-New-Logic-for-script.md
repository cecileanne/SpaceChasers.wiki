PROBLEM: we can ascertain probability of solar activity, and weather conditions after sunset for a given location (latitude and longitude). We have a start point for a location, but we do not have ending locations to recommend that will be dark enough (away from light pollution). We had originally planned on running a for loop of aurora.lives calls of latitude and longitude pairs north of the original location to look for activity and narrow it down, so in this scenario we're still running multiple calls but now instead of a range to search for ending locations, we can now use given locations to calculate distances (part of our MVP requirements that we hadn't solved yet)

POSSIBLE SOLUTION: We use registered dark spaces as the potential ending locations for these trips we will send users on.  

WHY: 
* It’s not redoing our work so much as giving us specific points to check against rather than searching a range of points. 
* It uses the same APIs (AurorasLive and OpenWeather) with the addition of Leaflet as our mapping API (which has a reachability function which is nice so it takes some of the math out of our hands). 
* It also doesn’t change our divs/design/results table at all
* Luckily, it also doesn’t even really change our issues that much too eihter

NEW LOGIC


`// // create an array of objects, where each object is a registered dark sky site `

`// const siteName {`

`//      latitude: 0.00000,`

`//      longitude: -0.00000`

`// }`



`// // could possibly run this upon page load and then save to local storage to grab`

`// // and if current time is not the same day of what is in location storage, the page would redo the call?`

`// // OR Some other sort of logic to not having to run this call again and again`

`// // OR we could run this call upon location submit button click with `

`// DOM message sent to the div right below the submit button with determinate progress bar `

`// "Checking today's Solar Activity"`

`// For Loop`

`// Run AJAX calls to AurorasLive for all of the objects in our array`

`// If any of the objects have a probability of 75 or higher, those get pushed to run through the next step`

`// else DOM message getting sent to the div where the table is:`

`// "We're sorry, solar activity isn't high enough today to view the Northern Lights"`

`// AND any progress DOM message is cleared`





`// PART 2: THIS PART CAN BE SWAPPED WITH PART 3`

`// For the objects that have probability of over 75%, for loop:`

`// Run AJAX calls to OpenWeather for the weather conditions of each location 1 hour after sunset `

`// DOM message sent to the div right below the submit button with determinate progress bar (replacing "Checking today's solar activity")`

`// "Checking today's weather"`

`// If any of these objects have clear weather, those get pushed to the possibly print to the table / for comparison to the user's location`

`// else DOM message getting sent to the div where the table is:`

`// "We're sorry, even though the solar flares are active, too many clouds or precipitation will block your view of the Northern Lights"`

`// AND any progress DOM message is cleared`





`// PART 3: THIS PART CAN BE SWAPPED WITH PART 2 - whatever is more efficient`

`// For locations that have 75% and higher probability of activity and clear weather 1 hour after sunset,`

`// For loop, run those location objects against the starting location to use the Leaflet API`
`// let distanceFromStartingLocation = (not using the haversine formula, which is a straight line) but with distanceTo function for Leaflet`
`// OR just use Leaflet's reachability function based on current time to sunset-- (minus one hour)`
`// send values to table`




`// when a user clicks on a table row, map updates and <div> with the instructions and inputs update to be driving directions.`




NOTES:
1. we would need to update our welcome message to include "In order to see the Northern Lights, you have to be far enough away from the man-made lights of a city, so we're showing you how to get to known locations that will be dark enough to view them"
2. for the credits (wherever we will put the information about the APIs we're using) we can also put something like "Locations are registered with the International Dark-Sky Association"