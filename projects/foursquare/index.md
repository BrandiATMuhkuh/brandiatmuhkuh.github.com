---
title: "Every Foursquare place – Jürgen Brandstetter, PhD"
description: "336,792 places on a single Google Map."
url: https://brandstetter.io/projects/foursquare/
---

![Every Foursquare place](https://brandstetter.io/images/projects/foresquareSuperMap-web.webp)

# Every Foursquare place

336,792 places on a single Google Map.

In October 2013 someone posted on [Hackernews](https://news.ycombinator.com/item?id=6513074) a link to a ~1Gb [Fouresquare](https://foursquare.com/) dataset. Since I enjoy working with geo-data, I though why not posting all foursquare locations on google map, using the google maps cluster library.

At the end I added 336792 unique points on google map. It took about 1 minute to read the data from the database (~500Mb) using websockets but about 10 minutes to visualise them. As soon as the cluster library reaches around 1000 objects it became much slower.

**My Job:** Everything\
**Team Members:** 1\
**My Age:** 26

## Technologies Used

- Websockets for data transfair
- [Deployd](http://www.deployd.com/) as simple nodejs server
- Google Maps Api
- [Google Maps Ultility Library](https://code.google.com/p/google-maps-utility-library-v3/) for clustering
