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

## Maps for engines

    meteo bake examples/day.meteo --out out --maps

writes `NAME.flow.png`, `NAME.clouds.png` and `NAME.maps.json` (which says how to decode them):

- the flow map is 32 texels wide with one row per moment (at most 1024 rows): R and G are the wind's velocity east and south (`v = (value / 127.5 - 1) * 40 m/s`), B its speed. The timeline's wind is the base; a gust pattern (about +-35% in speed, +-11 degrees) travels along the 2048 m strip with the wind. It is a one-dimensional strip, not a field over a world; there is no per-place wind.
- the cloud texture is 256 x 256 and tiles in both directions, equalised so that the share of texels above `1 - cover` is the cover. It stands for 4000 m. To use it: `shadow = smoothstep(1 - cover - 0.1, 1 - cover + 0.05, tex(p.xz / 4000 - offset))`, with `cover` the timeline's `cloud` column and `offset` growing by `wind / 4000` per second, so the shadows slide downwind and thicken with the cloud.
  `tools/cloud_shadow.gdshader` does exactly this on a big quad above the ground (multiply blend; set `clouds`, `cover` and `offset`). I ran it in Godot 4.7 under xvfb (opengl3): with the same texture, cover 0.2 gave a mean grey level of 138 and cover 0.6 gave 104, and moving `offset` by 0.25 changed the image (mean difference 37 of 255). I did not wire it into the `--godot` scene; you set the two uniforms from the timeline yourself.

## Sound

    meteo bake examples/day.meteo --out out --godot --refrain

writes `NAME.ref` (eight loops and two thunders for [refrain](https://github.com/javimosch/refrain), MT's audio tool: soft and strong wind, light and heavy rain, hail, blowing sand, thunder near and far) and `NAME.sound.json`, a cue sheet:
each loop's volume follows one number of the weather (wind speed for the wind, `rain` for the rain, `hail`, `dust`), from silent below a threshold to a set level, and each strike says when its thunder is due (flash time plus distance over 343 m/s), which sound to play and how loud.
If `refrain` is on your PATH, meteo runs it and the WAVs land beside the other files; otherwise run `refrain render NAME.ref --out DIR`. The Godot scene plays the loops and the thunder by itself when the WAVs sit beside the timeline;
anywhere else, read the cue sheet. The loops end on whole cycles of their swell, so they repeat without a seam. I checked the sounds with refrain's analyser and spectrograms and the playback in Godot (volumes, the thunder delay) but not by ear.

## In a terroir world

    meteo bake examples/day.meteo --out out --terroir world --at 16:00

writes into a [terroir](https://github.com/javimosch/terroir) world: the `fx` object of its `scene.json` for that moment (fog colour and density, sky, sun, rain; the other keys are kept, and a file that is not JSON is left alone),
`weather/NAME.timeline.json`, and `weather/precip.u8.z` with its `precip.json`: a mask of rain or snow intensity over a coarse grid (512 m by default) for every ten minutes, and `weather/dust.u8.z` when there is a sandstorm or smoke. A rain, snow, sand or smoke event crosses the map as a band moving with the wind,
passing the middle of the map at the event time, heavier on high ground, or, when the world has `layers/climate_temp.u8.z` and `climate_precip.u8.z`, scaled by the cell's climate rain (1 + 0.6 x (its rain / the world's mean rain - 1), within 0.5..1.5, instead of the height rule). A game can read it for visibility or grounded aircraft.

Rain or snow is decided per cell: the timeline's temperature plus the cell's climate offset (its mean annual temperature minus the world's mean) under 1 C is snow, so one front can snow on a cold high slope while it rains in the warm valley. A snow or blizzard event is snow up to 3 C with a climate layer, always without one; hail is never snow.
`weather/snow.u8.z` (+ `snow.json`, written only when some snow falls, same layout as `precip.u8.z`) holds the same intensity where the cell is snow and 0 elsewhere: rain = precip minus snow. With no climate layer the timeline's temperature decides for the whole map. `precip.json` says `climate_used` and where the snow file is (`null` if none).

`weather/wetness.u8.z` (+ `wetness.json`, the same grid and clock as `precip.json`) is the ground's wetness, 0..255, per cell and frame: the timeline's own model (rain wets at (1 - w) / 600 per second, sun and wind dry) run on every cell of the mask, starting dry.
Forest cover (the world's nav flag 16) takes 85% of the rain and dries slower (shade, less wind); high ground dries up to 1.5 times faster, low ground down to 0.5. Snow is separate: where the snow mask is set nothing wets the ground, and the layer does not show snow cover.
`wetness.json` has `mud_speed`: multipliers at wetness 0, 0.5 and 1 (foot 1 / 0.9 / 0.7, wheels 1 / 0.55 / 0.2, tracks 1 / 0.8 / 0.5). A game multiplies a unit's speed by the interpolation at the cell's wetness; wheels bog down first, tracks spread their weight, a walker only slows. The numbers are my choice, not measured; roads and bridges are yours to exempt. `diavolo world` accepts the result.

## The model

The sun comes from the standard declination and hour-angle formulas, so the length of the day, the noon height and the sunrise follow the latitude and the season; the tests check them at the equator and at the solstices. The moon is a simple offset from the sun by its phase.
Cloud, rain, snow and fog ease towards the targets that events set (over about ten minutes, so nothing switches on); the temperature follows a mean that falls with latitude and swings with the season and the day; rain below one degree falls as snow and settles; the ground gets wet in rain and dries with sun and wind;
the wind gusts and veers; a storm strikes where its seed says. Same file and seed, same timeline.

## Limits

- The sun and moon are approximations, not an ephemeris: solar time, a 365-day year, a simple moon.
- No volumetric clouds; the cloud texture is a shadow mask, not a sky. The sound is procedural noise shaped by refrain (wind, rain, hail, sand, thunder): serviceable ambience, not recordings; no snow or fog sound yet.
- One place at a time: a front crosses a terroir world as a band, but the weather does not differ between places except by that front and the height.
- Linux x86-64.

## Where it comes from

The idea of weather as a headless, seeded state that several views can follow was inspired by [AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) (MIT). No code from it is used; the model and the file format are written here.

## Telemetry

meteo sends anonymous usage counts after `bake`: tool, version, install/run/error, verb, OS, architecture, exit class and time. No identity, arguments, file names, paths or your data.
It says so on stderr the first time. `meteo telemetry` prints the exact payload. Turn it off with `METEO_TELEMETRY=0`, `DO_NOT_TRACK=1` or `meteo telemetry --off`; it is off in CI.

More from [Machin Technologies](https://machin-technologies.intrane.fr).
