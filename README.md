# Amtrak Live Map

An interactive browser map for currently active Amtrak trains.

## Run locally

Download `amtrak-live-map.html` from this repository and open it in a current browser. The app polls the train feed every 30 seconds. It uses Leaflet for the interactive map and Esri World Street Map tiles for the basemap.

## Data source and limits

Train positions and status come from Amtraker, a community mirror of Amtrak public tracker data. Availability and update timing depend on that service and on Amtrak’s latest position reports. This project is not affiliated with Amtrak.

- Train data: [Amtraker](https://amtraker.com) ([API project and documentation](https://github.com/piemadd/amtrak))
- Official tracker: [Amtrak Track Your Train](https://www.amtrak.com/track-your-train.html)
- Basemap: Esri World Street Map; full map attribution appears on the map.
