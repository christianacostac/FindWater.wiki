Job to be done: Open the app -> get a location (GPS, map pin, or place search) -> see nearby mapped drinking water on a map + list -> open directions 

## Core features (today) 
* Geolocation, map pin, Miami shortcut
* Global place search (Nominatim, up to 5 suggestions as you type) 
* Radius steps: 1/2/5/10 km
* Map + draggable results sheet 
* In-memory cache for same area / shrink-radius searches. 

## Honest Limits 
* Distance is straight-line, not walking routes 
* Data is OSM-mapped points only - empty ≠ "no water exists" 
* "Free" is aspirational - no fee/access filtering yet 
* Overpass/Nominatim are public APIs - can be slow or return 502 

## Out of scope for MVP 
* Reviews/ratings 
* Paid/bottled water 
* Accounts/social 