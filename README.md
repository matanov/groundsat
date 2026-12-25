# Groundsat

**See where satellites are, when they pass over a ground station, and whether the radio link would actually close, from the orbit to the margin in dB.**

**[Open groundsat.com →](https://groundsat.com)** Free, no sign-up, works in the browser.

[![Groundsat: satellites, ground stations and passes on a 3-D globe](screenshots/hero.png)](https://groundsat.com)

[![Video tour: search the catalogue, add a station, pick a pass, read its link budget](screenshots/tutorial.jpg)](https://groundsat.com/media/groundsat-tutorial.mp4)
*A 70-second tour, captioned: find a satellite, add a ground station, pick a pass (sky plot, elevation, Doppler), read its link budget, change the speed of time, share, and the manoeuvres page (4.4 MB, no sound).*

## What you can do

### Track satellites and their passes
Pick from about 17,000 satellites (weather, Earth observation, CubeSats, amateur radio, GNSS…), add ground stations, and see every pass over the next day on a timeline: green where the link closes with margin, amber where it's tight, grey where the satellite is only in view (or coloured by how fast the link could go), with a yellow mark where you could see it by eye. Pick a pass to see where it crosses the sky (a sky plot), its elevation, link margin and Doppler shift over time, and how much data it could bring down, and save a second-by-second pointing file for a rotator or radio. Or switch the timeline to a **list of every pass**, sort it by margin, data or when it's visible by eye, and save it as a spreadsheet (CSV) or a calendar file. A whole constellation over one station takes one link:

[![All ICEYE satellites over KSAT Svalbard](screenshots/demo-iceye.png)](https://groundsat.com/#sats=43800,44390,46496,46497,56963,58288,58302,59100,59102,59103,60539,60546,60548,60549,62384,62389,62698,62700,62705,62707,63253,63255,63257,63258,64570,64572,64574,64578,64581,64584,66300,66301,66302,66751,66752,66753,66754,66755,67372,67373,68494,68496,68497,68500,68502,68504,68995,68996,69870,69889,69892,69893,100889,100894,100910,100914&gs=78.229,15.408,500,5,,,ag:ksat-svalbard)
*Demo: all 56 ICEYE satellites over KSAT's Svalbard station.*

[![Video: the ICEYE constellation over Svalbard, with time sped up](screenshots/demo-video.jpg)](https://groundsat.com/media/demo-iceye-svalbard.mp4)
*The same view in motion: time sped up, passes moving along the timeline (28 s, 4.6 MB, no sound).*

<p align="center">
  <a href="https://groundsat.com/#sats=43800,44390,46496,46497,56963,58288,58302,59100,59102,59103,60539,60546,60548,60549,62384,62389,62698,62700,62705,62707,63253,63255,63257,63258,64570,64572,64574,64578,64581,64584,66300,66301,66302,66751,66752,66753,66754,66755,67372,67373,68494,68496,68497,68500,68502,68504,68995,68996,69870,69889,69892,69893,100889,100894,100910,100914&gs=78.229,15.408,500,5,,,ag:ksat-svalbard"><img src="screenshots/demo-iceye-phone.png" width="260" alt="The same ICEYE view on a phone: the globe full screen and the passes in a sheet below"></a><br>
  <em>The same view on a phone: the globe full screen, passes in a sheet you drag up. On phones Groundsat is for looking; editing works on a larger screen.</em>
</p>

### Use real stations, or describe your own
Over 600 active SatNOGS stations, 82 agency sites (ESA, NASA, NOAA, DLR, JAXA, ISRO, Canada, Russia, China…) and about 230 commercial ones (KSAT, SSC, AWS, Leaf Space, ATLAS, Viasat…), with their dishes and bands. Or save your own station and say exactly what it receives: whole bands or frequency ranges, each with its dish or antenna, LNA noise figure and line loss, or a measured G/T, and its polarization loss.

### See the whole link budget
Every term for a satellite and a station, now or at the next pass's peak: EIRP, path loss, gases, rain, polarization and implementation losses, pointing, G/T, C/N0, Eb/N0, required, margin. Each input is marked as **yours**, **listed** (published data), **assumed** (a typical value for the band) or **computed**, so you can see what's still a guess and replace it with real numbers.

[![METEOR-M2 3's X-band link budget over ESA Kiruna](screenshots/demo-agency.png)](https://groundsat.com/#sats=44714,44057,100914,42063,57166,33591&gs=67.85713,20.96432,402,5,,,ag:esa-kiruna;35.4259,-116.88954,1001,5,,,ag:nasa-goldstone;-25.887,27.712,1545,5,,,ag:sansa-hartebeesthoek;-35.40242,148.98127,689,5,,,ag:nasa-canberra&tx=57166:8128000000:FM,33591:2247500000:BPSK&focus=57166)
*Demo: six satellites over ESA Kiruna, NASA Goldstone, Hartebeesthoek and Canberra, with METEOR-M2 3's X-band budget (open **Link budget** in the satellite panel).*

### "Can I work this satellite?"
Satellites often transmit in several bands. By default each station budgets every downlink it can actually receive (payload data and TT&C, which is real data and often the easiest thing to catch) and counts the best; beacons are left out, because a bare carrier closes almost anywhere. You can switch to one chosen downlink, or to *anything, beacons too*. When a satellite's passes stay grey, Groundsat says why: no downlinks listed, no station that receives its bands, only a beacon in reach, or not enough margin with the assumed values.

### Share a scenario
One link carries what's on screen (satellites, your stations and their bands, your downlinks, the time and the camera, the map, which panels are open, the picked pass and the link budget) and each satellite's orbit as it was. The recipient can watch it with today's orbits or **replay it exactly as sent**, and save what they like. Signed in, you get short links too.

### See who manoeuvred
The **[manoeuvres page](https://groundsat.com/maneuvers)** lists orbit changes found in the public orbital elements over the last 30 days: altitude raises and lowers, plane changes and shape changes, with the smallest Δv that explains each one and a confidence; a move over several days is one manoeuvre. Satellites in their final decay have their own list. Charts show how many satellites manoeuvred each day, by orbit, and which constellations moved most. Updated about every 6 hours; estimates, not operator data.

### Use it without internet
A standalone copy runs on any computer with [Node.js](https://nodejs.org) and nothing else: no install, no internet, nothing sent anywhere.

1. Download **[groundsat-standalone.zip](https://github.com/matanov/groundsat/releases/download/standalone/groundsat-standalone.zip)**, unzip it, and double-click `Groundsat.cmd` (on macOS or Linux: `node serve.mjs`).
2. Bring the newest data with you: **[groundsat-catalog.json](https://github.com/matanov/groundsat/releases/download/data/groundsat-catalog.json)** (orbits and transmitters, ~8 MB) and **[groundsat-stations.json](https://github.com/matanov/groundsat/releases/download/data/groundsat-stations.json)** (ground stations), refreshed about every 6 hours.
3. In Groundsat, **Data → import** both files. To update later, import newer ones; your own stations, satellites and notes stay. **Export workspace** saves everything in one file to move or back up.

## How accurate is it?

- **Orbits:** SGP4/SDP4, the standard model for public orbital elements, via [satellite.js](https://github.com/shashwatak/satellite-js). Checked against Vallado's official SGP4 verification set: 32 test orbits, 666 points, agreement within **0.12 mm**. The verification runs with every build. Across the whole live catalogue (about 17,000 satellites) it also matches Vallado's reference code, via the Python `sgp4` package, to within a millimetre for nearly every satellite a week out. In practice, accuracy is limited by the public elements themselves: about a kilometre at epoch, growing by a few kilometres a day.
- **Where to point, and when:** azimuth, elevation and range checked against [Skyfield](https://rhodesmill.org/skyfield/), which applies the full Earth-orientation model: within **0.006°** of elevation and 45 m of range over 25,000 samples. Pass start and end times are within the 10-second sampling step, and the highest elevation of a pass is within 0.01°.
- **Atmosphere:** ITU-R P.676 (gases), P.838 / P.839 / P.618 (rain, with the rain height from ITU's own map at your station) and sky noise, checked against the [ITU-Rpy](https://github.com/inigodelportillo/ITU-Rpy) implementation: gases within 0.04 dB, rain within 0.5 % in 95 % of 432 test cases. The rain method in the newest P.618 revision (P.618-14) is unchanged; the effect of the newest gas revision (P.676-13) isn't checked yet.
- **Whole link budgets:** within 0.003 dB of an independent calculation from first principles for S-, X- and Ka-band cases.
- **Coding thresholds:** DVB-S2 Es/N0 thresholds and spectral efficiencies checked line by line against ETSI EN 302 307-1, Table 13.
- **What's estimated:** most satellites' transmit power and antenna gain aren't published anywhere, so typical values per band fill in until you enter real ones, always labelled. Not modelled yet: clouds, scintillation, ionospheric effects, interference, satellite antenna patterns. Doppler is shown for a picked pass (first order, from the orbit) but isn't part of the budget.

Margins are estimates. Don't use them for operational or safety decisions without independent checks.

## How it's built

```mermaid
flowchart TB
  subgraph sources["Public data"]
    CT["CelesTrak<br/>orbital elements"]
    SN["SatNOGS<br/>transmitters and stations"]
  end
  subgraph actions["GitHub Actions"]
    UPD["Catalogue update<br/>about every 6 hours"]
    DEP["Build and deploy"]
  end
  subgraph cloudflare["Cloudflare"]
    SITE["Static site<br/>Workers static assets"]
    API["Worker<br/>accounts API and sign-in"]
    DB[("D1 database<br/>accounts, saved items, short links")]
    CRON["Daily cleanup<br/>cron trigger"]
  end
  subgraph browser["Your browser"]
    APP["Groundsat app<br/>React and CesiumJS globe"]
    CALC["Orbits and link budgets<br/>SGP4 in a Web Worker"]
    LOCAL[("Browser storage<br/>your items")]
  end
  G["Google<br/>sign-in"]

  CT --> UPD
  SN --> UPD
  UPD --> DEP
  DEP --> SITE
  SITE --> APP
  APP --> CALC
  APP <--> LOCAL
  APP <-->|optional, signed in| API
  API <--> DB
  API <-->|Sign in with Google| G
  CRON --> DB
```

- **Your browser does the work.** The app downloads the satellite catalogue once, then computes positions (SGP4), passes and link budgets locally, the heavy part in a background Web Worker, so nothing about what you look at is sent anywhere. What you add is kept in the browser's storage.
- **GitHub Actions keep the data fresh.** About every 6 hours a scheduled job fetches orbital elements from CelesTrak and transmitters and stations from SatNOGS, checks them and packs them into small files; a second job builds the site and deploys it. Your browser never contacts CelesTrak or SatNOGS directly.
- **Cloudflare serves it.** The site is static files on Cloudflare's network (Workers static assets). A small Cloudflare Worker answers only the optional account requests: signing in, saving your items, and short scenario links. It runs only for those, with rate limits.
- **D1 holds accounts.** Cloudflare's SQLite database stores, for signed-in users only, their email address, their saved items and their short links. A daily scheduled task deletes expired sessions and links.
- **Google, only for sign-in.** "Sign in with Google" uses the standard OpenID Connect flow; Groundsat asks Google for your email address and nothing else.
- **Light to load.** A first visit downloads about **3 MB** (compressed): the app and the globe engine (~2.3 MB), the satellite index and stations (~0.3 MB), and only the map tiles in view. Satellite orbits come in 32 small shards, fetched only for the satellites you look at: 56 ICEYE satellites add about 1 MB. Coming back costs only a few tens of KB, because the app code is cached for a year and everything else is just checked for changes; new orbital data arrives when it's refreshed.
- **Made for phones too.** On a phone the layout changes: the globe fills the screen, time and speed sit in a slim bar, and the pass timeline, satellite details and stations live in a sheet you drag up from the bottom. Phones are for looking at shared views and scenarios; adding and editing stay on larger screens.
- **Works without the back end.** Everything except accounts runs from the static files alone, so a copy of the site works on a network with no internet; sign-in simply doesn't appear there.

The diagram is [Mermaid](https://mermaid.js.org) text in this README: edit it like any other text and GitHub redraws it.

## Privacy

No account is needed: what you add is saved in your browser. Signing in (optional, with Google) saves the same things to an account, so they're on every device: we keep your email address and your items, and nothing else. No ads, no trackers, no cookies for counting: the site only adds up how many times it's opened each day, with nothing about who; the page loads nothing from other sites. Details: [privacy](https://groundsat.com/privacy).

## Data and credits

Orbital elements from [CelesTrak](https://celestrak.org), refreshed about every 6 hours. Transmitters and stations from [SatNOGS](https://satnogs.org) (CC BY-SA 4.0). Agency and commercial stations from their operators' published pages, cited per station: see **[every station and its sources](STATIONS.md)**. Maps: world shaded relief by Tom Patterson ([shadedrelief.com](https://www.shadedrelief.com), public domain), Blue Marble Next Generation imagery courtesy of NASA, and [Natural Earth](https://www.naturalearthdata.com) (public domain). Globe: [CesiumJS](https://cesium.com/platform/cesiumjs/).

The full user guide is the [manual](https://groundsat.com/manual).

## Feedback

Found a bug, a wrong station, or a satellite whose radio details you know? **[Open an issue](../../issues/new)**. Questions and ideas are welcome in **[Discussions](../../discussions)**.

---

This repository holds Groundsat's documentation and issue tracker; the application's source code isn't published. The contents here are licensed under the [MIT License](LICENSE).
