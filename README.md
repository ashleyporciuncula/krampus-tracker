# Krampus Tracker

Follow Krampus around the world on Krampusnacht, 5 December.

He visits every city of 500,000 people or more (from Natural Earth), plus the Alpine towns where Krampus is at home, one time zone at a time from east to west. The list is in `stops.json`.

Live at https://ashleyporciuncula.github.io/krampus-tracker/

Map and city data: Natural Earth (via world-atlas and natural-earth-vector). Map: Leaflet.

## Active hours

Krampus works each city between set local hours, 5pm to 11pm by default. Change them in the address, for example `?start=2000&end=0000`. An end at or before the start runs past midnight.

## Test date

Add `date=2026-12-04` (or `date=today`) to run Krampusnacht on that evening instead of 5 December, for example `?date=today&start=2000&end=0000`.
