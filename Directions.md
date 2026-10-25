# Directions (offline routing)

Press **R** or use the Directions button. Choose **Drive**, **Cycle** or **Walk**, type or click the start and destination, add up to 10 stops, and drag the markers to adjust.

You get time, distance, a road-type bar and a turn-by-turn list. Export the route as **GPX** or **GeoJSON**, save it as a data layer, or copy it as text.

## How it works
The route network is built from the road layer of your map file, so it works fully offline. The first build takes a couple of minutes ([[First-Start-and-Indexing]]). A route across India (Delhi to Chennai) takes about 0.2 seconds.

## Good to know
- Times are estimates from road type. There is **no live traffic**.
- One-way streets are respected for cars and bicycles.
- The data date is the date of your map file.
- A map extract includes neighbouring countries' roads, so a route may cross a border when that is shorter. Add a stop to steer it.

## From your own app
```
GET /api/route?points=72.87,19.07;73.85,18.52&profile=car
```
See [[HTTP-API]].
