<div align="center">

# snow-globe

snow-globe is a personal internet TV station. You don't choose what is on, and that is the point.

**Tune in at [tv.brezgis.com](https://tv.brezgis.com).**

<img src="docs/demo.webp" alt="A station bump, in which the camera moves in on a snow globe that holds the whole TV station" width="100%">

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

<img src="docs/guide.webp" alt="The printed program guide opening over the broadcast" width="100%">

The snow-guide button lifts the program guide over whatever is on.

</td>
<td width="50%" align="center" valign="top">

<img src="docs/snowfield.webp" alt="A television showing colour bars in a snowy field at night" width="100%">

One bump leaves a television outside overnight.

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

<img src="docs/jellyfish.webp" alt="A deep-sea jellyfish with a caption beside it" width="100%">

Another one checks in on a jellyfish 3,700 meters down.

</td>
<td width="50%" align="center" valign="top">

<img src="docs/lava.webp" alt="A lake of lava glowing under smoke" width="100%">

This one watches a lake of lava at the top of Kīlauea.

</td>
</tr>
</table>

It plays curated YouTube playlists on a clock, so everyone who is watching sees the same thing at the same moment,
with Adult Swim-style bumps between the videos. The programming changes with the time of day and is reshuffled
every day.

Everything is separate now. You scroll alone, you choose alone, and your feed is yours and nobody else's.
snow-globe is a tiny act of resistance, a shared broadcast where everybody watches whatever is on, the way television used to work. If
you and a stranger both open the page at 10:47 PM on a Tuesday, you are watching the same video at the same
timestamp.

## What's on

| Block | Hours | What it plays |
|---|---|---|
| Dead Hours | 2–8 AM | NRK-style slow TV trains, a seven-hour London canal, the Apollo 11 moonwalk, Pages from Ceefax, rain at night |
| Morning | 8 AM–12 PM | People making things (Haanstra's *Glas*, *Chairmaker*, Shoji Hamada, bookbinding), Painlevé, Zoo Quest, Mister Rogers, Rambalac walks |
| Afternoon | 12–6 PM | James Burke's Connections, Bell Labs and AT&T Archives, BBC Open University, Eames, Kievnauchfilm |
| Evening | 6–10 PM | Feynman, Sagan, Alan Watts, *Disappearing World*, Les Blank, Herzog, Nina Simone, Coltrane, Alice Coltrane, Monk, a few Tiny Desks |
| Late Night | 10 PM–2 AM | Chris Marker, Švankmajer, Maya Deren, Brakhage, Fischinger, McLaren, Norstein, Zagreb Film, Nam June Paik, vintage Sesame Street |

That is 137 videos and a little over 82 hours. The **snow-guide** button at the bottom left lifts a printed program
guide over the video, with the real schedule for the rest of this block and the next two.

The station prefers primary sources to commentary. It shows the Feynman lecture itself and not a video essay about
Feynman. It also likes things you would never search for, and it lets a 45-second Sesame Street typewriter
animation sit next to a 28-minute Chris Marker film.

## How it works

There is no backend, no database, and no streaming server. The only server is the clock. The page picks the
block for the current time, shuffles its playlist with today's date as the seed, works out the position from the
seconds since the block started, and asks YouTube to play that video from that second. Every duration in the
playlists is exact, because the whole schedule is computed from them.

The bumps are short produced films, each exactly 12.000 seconds long. They use public-domain
footage (Fred Ott's 1894 sneeze, Market Street in 1906, a jellyfish 3,700 meters down, a lava lake), small 3D set
pieces made in Blender, and plain type on black. Their order is seeded by the date too, so everyone sees the same
bump at the same moment.

> *"you're watching a website pretend to be a TV. we're both okay with this."*

## Run it

It is a pure static site, but the YouTube embed doesn't like `file://`, so it needs a local server.

```sh
git clone https://github.com/brezgis/snow-globe.git
cd snow-globe
python3 -m http.server 8765
# open http://localhost:8765
```

`python3 tv-guide.py` prints the day's schedule with the same shuffle as the page, and `--bumps` also names the
bump after each program.

<details>
<summary>Adding a video</summary>

Edit the JSON files in `playlists/`. Each entry has the YouTube ID, a title, and the exact length in seconds.

```json
{ "id": "dQw4w9WgXcQ", "title": "Something Familiar", "duration": 212 }
```

Check first that the video can be embedded. This prints 200 when it can, and 401 or 404 when it can't.

```sh
curl -s -o /dev/null -w "%{http_code}" \
  "https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=VIDEO_ID&format=json"
```

</details>

<details>
<summary>Working on the bumps</summary>

The films, their posters, and their manifest are in `bumps/`, and `bumps/src/` holds the build script, the
Blender scenes, and `music.py`, which synthesizes the music and sound. The original bumps, drawn live in the
browser, are still in `bumps.js`, and one of them stands in whenever a film can't be loaded.

On the channel itself, `/#bump=station` previews one bump. In the console, `listBumps()` lists them,
`testBump('station')` runs one, and `bumpSchedule()` shows the order for the current block. There is also a bump
reel, but it is hidden in the snow-guide for you to find.

</details>

## Credits and licence

The code is [MIT licensed](LICENSE). The videos play through the YouTube embed and belong to their makers. The
sources and licences of the bump footage are in [`bumps/CREDITS.md`](bumps/CREDITS.md). The typefaces are Space Mono and Inter.

*the signal is the show.*
