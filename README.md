# meteo

Weather as data, for agents and games: describe a place, a season, an hour and a few events in a short text file, and `meteo` writes a deterministic timeline of sun, sky colours, wind, rain, snow, fog, ground wetness and lightning,
a rain front that crosses a terroir world, and a Godot 4 scene that plays it. One native binary, no GPU, no engine.

Free for noncommercial use. **Commercial use needs a licence: javi@intrane.fr** (draft terms in [COMMERCIAL.md](COMMERCIAL.md); the licence choice is not final).

    meteo guide                                  # the file format, as JSON
    meteo bake examples/day.meteo --out out --godot

A weather file:

    weather day
      place 46                  # latitude
      day 200                   # day of the year
      hour 05:00                # the start, solar time
      hours 24
      wind 5 250                # m/s, the bearing it blows FROM
      base fair                 # clear | fair | cloudy | overcast | fog
      event 15:00 50m storm 0.9 veer 70     # a storm with lightning; the wind turns 70 degrees
      event 21:30 40m rain 0.4

`meteo guide` lists every key: temperature, a moon phase, a compass rotation for your map, the step between samples, a seed, and the event kinds: `rain`, `drizzle`, `snow`, `blizzard`, `storm`, `hail`, `fog`, `sandstorm`, `smoke`, `heatwave`, `clear`, `cloudy`.
A storm and a hail bring lightning; a blizzard blows hard; a sandstorm and smoke tint the sky and cut the visibility; a heat wave adds up to 9 degrees. Durations take `40m`, `2h`, `90s` or `2h30m`.

![four weathers in a Godot 4 scene: a storm with rain and hail, a snow blizzard, valley fog and a sandstorm](docs/gallery.jpg)

## What it makes

For each weather, in `--out DIR`:

- `NAME.timeline.json`: one row per step (60 s by default). The columns are named in the file: `sun_az`, `sun_el`, the sun's colour and energy, the moon, the sky's horizon and zenith colours, `cloud`, `rain`, `snow`, `fog_density`, `wind_x`, `wind_z`,
  `temp_c`, `wetness`, `snow_cm`, `visibility_m`, a `flash` on the steps with lightning, and `dust`, `smoke` and `hail`. A `lightning` list gives each strike's time, bearing, distance and the delay of its thunder (distance over 343 m/s).
- `NAME.lut.png`: the sky at the horizon and at the zenith, the sun and the fog as four rows of colour, one column per step (sRGB), for engines that would rather read a texture
- `NAME.preview.png`: a chart of the day: the sky on top, then cloud, rain, snow, wind, temperature, wetness and the lightning against the hours
- a JSON report: sunrise, sunset, peaks (rain, wind, temperature, wetness, snow, minimum visibility), the number of strikes

Units are metres, seconds and degrees; x is east, z is south, y is up; azimuths are compass bearings from north, clockwise; `wind_x` and `wind_z` are where the air goes. Colours are linear RGB.

## In Godot 4

`--godot` also writes `NAME.gd` and `NAME.tscn`. Copy them with the timeline into your project (`--godot-path res://fx` says where) and instance the scene: it moves a sun and a moon light, paints a procedural sky, sets the fog, makes rain and snow around the camera,
flashes the lightning, and emits a `thunder(delay_s, bearing_deg, distance_m)` signal when a strike is due to be heard. `speed` sets how many timeline seconds pass per real second, and the node's `state` dictionary says what is playing now.
The demo in `godot/demo` (open it with `godot --path godot/demo`) plays four weathers over a small village: a storm day with hail, a snow day with a blizzard, a valley fog and a desert sandstorm.

## In a terroir world

    meteo bake examples/day.meteo --out out --terroir world --at 16:00

writes into a [terroir](https://github.com/javimosch/terroir) world: the `fx` object of its `scene.json` for that moment (fog colour and density, sky, sun, rain; the other keys are kept, and a file that is not JSON is left alone),
`weather/NAME.timeline.json`, and `weather/precip.u8.z` with its `precip.json`: a mask of rain or snow intensity over a coarse grid (512 m by default) for every ten minutes, and `weather/dust.u8.z` when there is a sandstorm or smoke. A rain, snow, sand or smoke event crosses the map as a band moving with the wind,
passing the middle of the map at the event time, heavier on high ground. A game can read it for visibility, wet ground or grounded aircraft. `diavolo world` accepts the result.

## The model

The sun comes from the standard declination and hour-angle formulas, so the length of the day, the noon height and the sunrise follow the latitude and the season; the tests check them at the equator and at the solstices. The moon is a simple offset from the sun by its phase.
Cloud, rain, snow and fog ease towards the targets that events set (over about ten minutes, so nothing switches on); the temperature follows a mean that falls with latitude and swings with the season and the day; rain below one degree falls as snow and settles; the ground gets wet in rain and dries with sun and wind;
the wind gusts and veers; a storm strikes where its seed says. Same file and seed, same timeline.

## Limits

- The sun and moon are approximations, not an ephemeris: solar time, a 365-day year, a simple moon.
- No volumetric clouds, no clouds as data, no sound (the thunder delay is given, the sound is yours or refrain's).
- One place at a time: a front crosses a terroir world as a band, but the weather does not differ between places except by that front and the height.
- Linux x86-64.

## Where it comes from

The idea of weather as a headless, seeded state that several views can follow was inspired by [AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) (MIT). No code from it is used; the model and the file format are written here.

## Telemetry

meteo sends anonymous usage counts after `bake`: tool, version, install/run/error, verb, OS, architecture, exit class and time. No identity, arguments, file names, paths or your data.
It says so on stderr the first time. `meteo telemetry` prints the exact payload. Turn it off with `METEO_TELEMETRY=0`, `DO_NOT_TRACK=1` or `meteo telemetry --off`; it is off in CI.

More from [Machin Technologies](https://machin-technologies.intrane.fr).
