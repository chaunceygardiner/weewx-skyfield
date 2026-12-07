# weewx-skyfield change history

## 2.x (in progress)
- The manual's Accuracy page notes a Skyfield bug that can, rarely, give
  a wrong rise, set or transit time for a comet on the day of its
  perihelion, with links to the Skyfield issue and the submitted fix.

## 2.12.1 (2026/12/07)
- Live positions are faster.  A body's position at an instant is now
  computed once and shared by all of its tags, where each tag (`alt`,
  `az`, `earth_distance`, `mag`, ...) used to compute it afresh.  No value
  changes.  With weewx-loopdata, which asks these tags every loop packet,
  the Celestial skin's fields went from about 340 ms a packet to about
  60 ms on a Raspberry Pi 5.
- Comet positions are much faster.  A comet's position at one instant is
  now stepped from an exact orbital position about 17 minutes away at most
  instead of being computed from perihelion each time; the difference is
  under a meter.  Rise, set and transit searches still use the exact
  computation.
- Satellite pass searches are about three times faster.  They now use the
  shorter IAU 2000B nutation series, as Skyfield's own almanac searches
  do.  A satellite's altitude and azimuth are unaffected, and a visible
  window's start or end can move by no more than the search's own
  precision (under a tenth of a second).
- The manual gives the pip commands for Debian 12 "bookworm", whose
  packaged Skyfield is too old, for both installing and upgrading.

## 2.12 (2026/10/26)
- A satellite pass now counts as visible only if you can actually see it:
  for at least a minute, the satellite must be sunlit, the sun at least 6°
  below the horizon, and the satellite at least 10° up, all at the same
  time.  This applies to `next_visible_pass`, `.visible`, and the Sky
  page's satellite rows and pass chart.  Before, a pass counted if it was
  lit against a dark sky at its rise, highest point or set, so passes were
  listed that could not be seen: Terra from Palo Alto on 2026-10-26 was
  listed as peaking at 90°, but could be seen for only 40 seconds, never
  above 2.4°.  In one week over Palo Alto, 9 of the 25 passes listed could
  not be seen.
- Every pass has ten new attributes for the part you can see, its visible
  window: `visible_start`, `visible_peak` and `visible_end` (when it comes
  into view, is highest, and goes out of view), each also with `_altitude`
  and `_azimuth`, plus `visible_duration`.  They are on both `next_pass`
  and `next_visible_pass`, and read N/A when the pass is not visible.  The
  existing attributes (`rise`, `culmination`, `set`, `max_altitude`, the
  azimuths and `duration`) still describe the whole pass, from horizon to
  horizon.
- `next_visible_pass` moves on to the next visible pass as soon as the
  visible window closes, often minutes before the satellite sets;
  `next_pass` still waits for it to set.  With weewx-loopdata, a group of
  `next_visible_pass` fields is kept until the latest time among them has
  passed, so leave `.set` out of a group that should move on with the
  window.
- The satellite rows describe the visible window: where the satellite
  comes into view, its highest point, where it disappears, and for how
  long.
- The pass chart shows the sky at the visible window's highest point.  The
  visible part is drawn solid over the dashed whole pass, with its start
  and end times at its ends, and the heading gives the window's times and
  highest point.  The satellite panel's explanation of "visible" and the
  chart's caption are rewritten in every language, and Spanish and Italian
  now say "máximo" and "massimo" for the highest point; these translations
  are not yet reviewed by native speakers.
- The orrery's names no longer print over other bodies.  Each is placed
  clear of every planet, comet, comet tail and the 0° mark, and nearer its
  own body than any other, wherever there is room.  The 0° mark moves off
  the end of its line when a body sits there, and a comet at the edge of
  the chart draws a shorter tail so it stays on the chart.  In a tight
  crowd, especially on the narrow (phone) layout, a name can still end up
  nearer a neighbor.
- Names on the sky dome and the pass chart are placed better.  Each name
  tries its mark's right side, then its left, then a row below or above,
  and takes the first spot clear of marks, comet tails and other names
  and not closer to another body.  Over two years of sample skies, names
  more than two rows from their mark dropped from one in eight to almost
  none on the full-size dome, and from nearly half to one in eight on the
  narrow one.  The 30° and 60° figures move off a mark that sits on them,
  comet tails stop at the horizon, and a name too long for either side
  stays on the chart.  Meteor radiant names, which give way when space is
  tight, appear slightly less often on a crowded dome.
- The Dutch, Spanish, Italian, Norwegian and Swedish translations are no
  longer marked Beta, in the files, the manual and the README.  Every one
  is complete and has shipped for months; a native speaker's review, when
  one comes, is credited in the file and the manual's table as before.

## 2.11 (2026/10/23)
- A configured comet no longer goes missing for two days when the Minor
  Planet Center answers with only part of its CometEls.txt, which it does
  while rebuilding the file (on 2026-10-23 it served 261 of its 965 comets
  for about 40 minutes, Halley and Hale-Bopp not among them).  An answer
  is now judged against the cached file: one with fewer than 95% as many
  comets, or lacking a configured comet the cached file has, is refused,
  the cached file serving on, and the MPC is asked again three hours later
  (every two days and three hours once the cached file is three days old).
  Since the MPC also drops faded comets, once the cached file is seven
  days old the next answer is saved whatever it is, and a comet it lacks
  reads N/A as before.  Nothing is remembered between fetches, so a
  restart or a failed fetch cannot change what is saved.
- A failed comet fetch with no cached file is retried three hours later
  instead of two days later, since the station has no comets at all until
  one succeeds; after a 403 or 429, which mean the MPC is refusing the
  station, and whenever a cached file is serving, it waits two days and
  three hours.  The waits are not whole days, so a retry no longer lands
  at the same time of day as the last.
- A comet file that weewxd cannot save (a cache directory owned by
  another user) is reported as that, naming the directory, rather than
  as a failed download.
- The installer no longer fetches satellite or comet elements, and no
  longer creates or changes the ownership of the cache directory.  weewxd
  fetches whatever is missing or stale within seconds of starting, in
  every configuration, so the install has no network step and no second
  copy of the fetch rules; a wrong NORAD number or a failed download is
  reported in weewxd's log instead of on the install's screen.
- The cached comet file is now the MPC's bytes exactly as sent, and the
  tags read it the same way the fetch does, so a byte the MPC never sends
  can no longer raise an error at report time.

## 2.10 (2026/10/14)
- ACTION REQUIRED, if you use satellites on Skyfield 1.47 or 1.48:
  upgrade Skyfield (`pip install --upgrade skyfield` in WeeWX's
  environment).  Satellites now need 1.49 or later, because their
  elements arrive in the OMM format, which earlier Skyfield cannot read.
  On 1.47 or 1.48 satellites stop working after this upgrade, though it
  can take up to 7 days for them to stop; everything else works as
  before.
- The install now stops before changing anything on a Skyfield older than
  1.47, which the almanac has always needed, rather than installing an
  almanac that then declines to run.
- Satellite elements are fetched from CelesTrak as OMM in CSV form rather
  than as TLEs.  A TLE has room for only five digits of catalog number,
  and the catalog passed 99999 in July 2026, so a satellite launched since
  could not be followed at all.  Satellites numbered up to 339999 now
  work, the highest SGP4 takes; a number past it is refused at startup
  and skipped at install, with the reason.
- Each satellite's elements are cached as `wxskyfield_sat_<norad>.csv`,
  CelesTrak's answer exactly as it came.  The upgrade adds no request to
  CelesTrak: an old `.tle` file serves until that satellite's elements
  are next due, when the fetch writes the `.csv` and deletes the `.tle`.
  The installer does the same.
- A station that runs with `satellite_downloads = false` and supplies its
  own files may supply either form: `.csv` (CelesTrak's, or Space-Track's
  OMM CSV, whose extra columns are ignored) or `.tle`, whose catalog
  number may now be written in the Alpha-5 form (`E8493` is 148493).
  Where both are there, the one with the later epoch is used.  With
  downloads off the extension never deletes either.

## 2.9 (2026/10/14)
- The extension now stops asking CelesTrak at the first answer that is
  not a good one, as CelesTrak's usage policy requires.  2.8 stopped only
  for a 403, 404 or 429, and still retried everything else five minutes
  later, doubling: a 500 or 503 from a server under load, a timeout, a
  refused connection.  Retrying through those is how an address ends up
  in CelesTrak's firewall.  Now any failure but a 404 ends the round: the
  satellites after it are not asked for, and no satellite is asked again
  for three hours, the normal cadence.  A 404 saying "No GP data found"
  is a catalog number CelesTrak does not carry, a typo or a decayed
  object: that satellite is not asked for again until weewxd restarts,
  and the others are still fetched.  Any other 404, which CelesTrak's
  policy says means an outdated URL, ends the round like the rest.  Each stop is logged once as an error with
  the server's own words, for a person to look at.  There are no quick
  retries of any kind; restarting weewxd asks again at once.
- A redirect is no longer followed.  CelesTrak answers 301 to an
  outdated URL and wants it noticed, so a 301 (or any 3xx) now ends the
  round like any other answer instead of being followed silently.
- The comet elements from the Minor Planet Center follow the same rule:
  any failure waits the full two days before the next try.
- The installer follows it too: CelesTrak's "No GP data found" skips
  that satellite, and any other failure stops asking for the rest, which
  weewxd asks for when it starts.  Two names for one catalog number are
  one request, as in weewxd.

## 2.8.1 (2026/10/10)
- WeeWX can always stop.  weewxd shuts down by raising its Terminate
  exception inside whatever the main thread is running at that instant,
  and Terminate is an ordinary Exception, so the satellite and comet
  element refreshers -- which run on the main thread at startup and at
  every archive record -- could catch the shutdown as a failure of their
  own, log it and carry on, leaving weewxd running until systemd killed it
  90 seconds later.  The window was a few microseconds per archive record,
  but it was there.  Both now hand Terminate back before doing anything
  else, as the engine's startup already did, and the check recognizes the
  running weewxd's own class rather than any exception that happens to
  share its name.

## 2.8 (2026/10/09)
- A 403, 404 or 429 from CelesTrak or the Minor Planet Center gets no
  quick retries.  Every failed fetch used to retry in five minutes, doubling up
  to the normal cadence, for as long as it failed -- which is right for a
  timeout or a 500, and wrong for a 403 or 404: CelesTrak sends 403 to an
  address that has asked too often, and says that an address which keeps
  repeating the request is blocked outright.  Now the fetch waits one
  full cadence -- three hours, two days for comets -- before asking
  again: for that one satellite after a 404, which is about a catalog
  number CelesTrak does not carry, and for every satellite after a 403
  or 429, which are about the address.  The cached elements are kept,
  and the answer's own words are logged as an error, once per attempt,
  so the reason is in the log instead of a warning every few minutes.
- On the dark Sky page the lines between rows and sections can be seen.
  The rules between the planet and satellite rows, between the table's
  rows, under the header and over the footer were drawn in the color of
  the cards' own outlines, which scores nothing against either the card
  or the page (APCA Lc 0) -- the lines were there and invisible.  Each
  now scores on the dark page what the same line scores on the light
  one, against the ground it sits on: Lc 26 on a card, Lc 15 on the
  page.  The light theme is unchanged.  A skin of your own that copies
  sky.css picks this up as two new tokens, --divider for lines on a
  card and --page-divider for lines on the page, both #C9CFD8 on the
  light theme.

## 2.7.1 (2026/09/20)
- The Sky page's Next Visible Pass chart is drawn at a readable size.
  It is the same size of drawing as the sky dome, but it sat in the
  page's fixed-width side column, which drew it at 58 percent and put
  every label on it -- the altitude rings, the star and constellation
  names, the satellite's name, the pass times -- at 5.8 pixels.  A wider
  monitor did not help, because that column does not grow.  It now sits
  directly below the dome, where the page is wide enough to draw it, and
  reads at the same size the dome does.  Nothing is left off the chart.

## 2.7 (2026/09/20)
- The Sky page reads on a phone.  Every chart is now drawn twice -- the
  wide drawing this page has always shown, and a second one laid out for
  a hand -- and the page shows whichever the reader's screen calls for,
  switching at 600 pixels.  Nothing is fetched and nothing is scripted.
  On a 320-pixel screen the wide charts put their axis labels at 2.5
  pixels and the sky dome's star names at 3.3; every label in the narrow
  drawings reads at 11 pixels or better, measured in a browser at 320 and
  390 pixels wide.
- The narrow drawing is a second drawing, not the wide one magnified.
  Enlarging the type in place would push the words into gutters, label
  pitches and row heights cut for small ones, where they collide and
  clip; the narrow frame is 360 units across with its own geometry
  throughout, and thins detail rather than shrinking it: hours numbered
  every six rather than every three, fifteen phase discs at twice the
  size instead of thirty, month names and axis numbers thinned, and the
  dome's star census cut to magnitude 4.0 so the smaller sky is no denser
  than the big one.  Every body, every curve and every twilight band is
  still drawn.  The rise-and-set panel's rows are relaid: the body's name
  and its times go on a line of their own with the bar full width
  underneath, because a 360-unit row cannot hold a name column, a day of
  bar and a "12:45 PM -> 12:59 PM" time column side by side.
- Skins embedding the panels get the same second drawing: every chart
  method takes narrow=True.  The wide frame is unchanged, byte for
  byte, apart from the ring-label fix below, so a skin that asks for
  nothing draws what it drew before.  A
  narrow drawing carries the class sky-narrow and brings its own label
  sizes with it, so no stylesheet work is needed to use one; the manual's
  panels page has the three lines of CSS for serving both from one URL,
  and what each panel thins.
- A narrow sky chart declares its own center and radius on the `<svg>`
  root, as data-dome-cx, data-dome-cy and data-dome-r.  A live page that
  repositions marks by projecting altitude and azimuth needs them: the
  narrow dome is not the wide dome's 340/348/296, and a chart without
  these attributes is the wide frame, whose geometry is frozen and
  published.  A page showing both frames carries two copies of every
  mark, so move them with querySelectorAll.
- The sky dome's and pass chart's altitude rings are labeled correctly.
  The two numbers were crossed: the label reading 30 degrees sat on the
  60-degree ring and the one reading 60 on the 30-degree ring, in both
  themes, and had been since 1.0 -- the first release drew both rings
  and both numbers, and crossed them.  On this projection the
  zenith is the center of the chart and the horizon is the rim, so
  altitude counts down as the radius counts up -- the first ring out
  from the middle is 60, not 30.  The rings themselves were always drawn
  in the right places; only the two numbers beside them were wrong, and
  the manual's screenshots have been recaptured.
- The bundled page spends less padding on a phone, which is what leaves
  the narrow drawings the width their type was sized for.
- The page asks for its stylesheet and script by version --
  sky.css?v=2.7 -- so a reader's browser cannot serve the previous
  release's cached copy against this release's markup.  It matters from
  this release on: the rules that choose between the wide and the
  narrow drawing live in the stylesheet, so a stale one shows both
  drawings stacked, where before it cost only a color.  A skin
  embedding the panels wants the same for whichever stylesheet carries
  the rules it copied; $sky_page.asset('name') builds the link.
- Cost of the second drawing, measured on a Raspberry Pi 5: about one
  second of page generation and 28 KB more over the wire (the page goes
  from 49 KB to 77 KB gzipped).  Both drawings come out of the same
  almanac evaluations; only the markup is built twice.

## 2.6.2 (2026/09/19)
- A deviation from WeeWX's built-in almanac, which is incorrect here:
  visible_change() with use_center=1 measures both days to the body's
  center.  WeeWX measures today to the center and the earlier day to the
  upper limb, so the sun's radius goes into the earlier day alone and
  $almanac.sun(use_center=1).visible_change() reads about 160 seconds
  too negative: a day "2 minutes, 22 seconds" shorter than the one
  before prints as "5 minutes, 3 seconds".  This extension had given
  WeeWX's answer since 1.0; it now gives the correct one, for the moon
  as for the sun.  Without use_center the two almanacs agree and nothing
  changes.  See "Differences from PyEphem" in the manual's accuracy page.

## 2.6.1 (2026/09/15)
- ACTION REQUIRED only if your skin overrides the Sky page's [Texts] for
  a date, clock or duration format: six keys are renamed, and an
  override under the old name silently stops applying.  "%a %b %-d" is
  now "%a, %b %-d", "%b %-d %Y" is "%b %-d, %Y", "%A, %B %-d %Y, %-H:%M
  %Z" is "%A, %B %-d, %Y, %-I:%M %p %Z", "{h}h {m}m" is "{h} h {m} m",
  "in {m} min" is "in {m} m", and the satellites panel's "appears {rise}
  · peaks {alt}° {culm} · disappears {set} · {m} min" ends "{m} m".
  A translation that is not one of the nine bundled languages should add
  the new "%-I:%M %p" key (to "%H:%M" for 24-hour times), or its clock
  times read 12-hour, and the new "{date}, {time}" key (to "{date} {time}"
  for no comma).
- Clock times on the English Sky page read 12-hour, "8:45 PM" where they
  read "20:45": the rise and set timeline, the planet table, the chips,
  the pass chart, the sky dome's pass times, the moon's perigee and
  apogee, and The Sun's Path's moonrise, moonset and transit labels, which
  had read the skin's time format with seconds ("16:47:33").  The other bundled languages keep 24-hour times.  An English
  report running in a locale with no AM/PM reads 24-hour as well, rather
  than printing a bare "8:45".
- Dates carry their comma: "Aug 17, 2027" on the eclipse chip, "Sun, Jun
  22" on the pass chart, the header's date, and a date with its time,
  "Jun 22, 3:11 AM" on the satellites panel and the moon's perigee and
  apogee.
- Durations are spaced and unpadded: "14 h 6 m" where they read "14h 06m",
  the equation of time reads "-1 m 56 s", its axis "+10 m", and a
  satellite pass counts down "in 5 m" and lasts "6 m".  The other
  bundled languages write minutes one way throughout, as "min": the
  equation of time had read "-1m 56s" in every language, and Danish and
  Dutch durations "14h 44m" and "14u 44m" beside "om 5 min" and "over 5
  min"; they now read "14 h 44 min" and "14 u 44 min".  Minutes are no
  longer zero-padded in any language, and a number never wraps away from
  its unit.
- The Rise & Set panel's time column widens to fit 12-hour times rather
  than running off the right edge.
- A satellite pass just under a day away no longer counts down "in 24 h",
  which the row's day count never prints.  The hour step rounded, so it
  also read later than the pass was -- "in 2 h" for a pass 1 h 40 m out.
  Every step now counts down to the whole unit reached, as the minute and
  day steps already did.

## 2.6 (2026/09/14)
- ACTION REQUIRED only if your skin copies the Sky page's night colors
  into its own stylesheet: they have moved, and a copied value will no
  longer match the panels.  `--muted` is now #C0C5D9 (was #8B93B8),
  `--brass` #E0C27F (was #D3A94C), `.conlab` #BBC5E3 (was #9DABD7), and
  `.skylab` and `.starlab` now take `var(--muted)` (were #9FA5C4).  The
  night palette's `muted`, `brass` and `dome_rim` follow, night Mars is
  #D06C56 (was #CE6750), and the paper plate's moon ring is #868686 (was
  #888888).  A skin that styles the classes rather than copying hexes
  needs nothing.
- Every piece of text on the Sky page now clears WCAG 2 contrast 4.5 and
  APCA Lc 60, in both themes, and every mark that must be seen clears 3.0
  and Lc 30.  The night theme's secondary gray and its brass accent read
  Lc 43 and Lc 58 against the panels, and the dome's star, constellation
  and degree labels Lc 46: each passed the WCAG ratio and each was hard to
  read.  They are lighter.  Measured on the rendered page glyph by glyph as well
  as by color, which is how a label drawn on the dome's gradient was
  scored against the gradient rather than against the panel.
- Star and constellation names on the sky dome are drawn at full strength
  at every hour.  While the sun was up they dimmed along with the star
  field, to where they could not be read against the daytime sky; the
  stars and constellation figures still dim.
- Labels on the sky dome and the pass chart step clear of body marks.  A
  planet's name could land on the sun's disc, and a pass's rise or set
  time on the moon's, where each read against the disc rather than the
  sky.  Names and times now step clear of every body where there is room,
  and a star or constellation name with no room beside its mark is left
  off, as it already was when it met another label.
- In the night theme the sun path's hour numbers could sit on the sun's
  yellow arc and vanish.  The labels and marks drawn over the twilight
  bands now carry a casing in the night band's color, as the light theme's
  already did, so a label reads against its casing wherever the arc runs
  under it.

## 2.5 (2026/09/12)
- ACTION REQUIRED only if you print a satellite time and want it to keep
  reading as a bare clock time: satellite times now render with their date.
  `$almanac.iss.next_visible_pass.rise` printed `03:11:25 AM`, which reads
  as tonight; it now prints `06/22/2025 03:11:25 AM`.  To get the old look
  back on one tag, format it in place --
  `$almanac.iss.next_visible_pass.rise.format(format_string="%X")` --
  rather than overriding
  `[Units] [[TimeFormats]] ephem_year`, which would also restyle the
  equinoxes, the moon-phase finders, meteor-shower peaks and a comet's
  perihelion.  Values are unchanged, and any tag read through `.raw` --
  which is how every live page here reads them -- is untouched.
- New: label layers on the sky dome and the pass chart, for a page that
  serves a phone layout and a desktop layout from one URL.  `dome_svg` and
  `pass_chart_html` take `label_layers=[(scale, media_query), ...]` beside
  `label_scale`: the marks are drawn once, the labels are laid out once per
  scale -- each layout with its own collision pass, so the bigger names
  find their own room -- and the chart's own `<style>` shows the layer whose
  media query the reader's viewport matches.  Nothing is fetched and
  nothing scripted; the chart is written once per report cycle and the
  browser picks the layer.  Each layout sits in `<g class="dome-labels"
  data-label-scale="...">`, the base layout included, and the `<svg>` root
  names its scales and its queries (`data-label-layers`,
  `data-label-media`), which the rules are scoped to, so any mix of charts
  shares a page without one chart's rules reaching another's labels.  A
  query is held to the characters a media query needs, its parentheses
  balanced (`(max-width: 600px)`; the range syntax `(width < 600px)` is
  refused, because the query is written inside inline SVG where `<` is
  markup), and a bad query, scale or pair raises a template error naming
  what is allowed.  See docs/panels.md.  Asked for by weewx-celestial, whose
  9.3 had been fetching a second fragment set per scale to get the same
  effect.
- Changed, on every dome and pass chart: the labels now all sit together in
  one `<g class="dome-labels">` group at the end of the SVG.  The cardinals,
  the 30/60-degree ring figures and a pass's rise and set times used to be
  written beside the marks they annotate; the ring figures therefore now
  draw above the stars rather than under them, so a star no longer prints
  over a figure.  Every label's position and size is unchanged for the
  same `label_scale`; an embedding page that finds labels by class or by
  `data-body` sees the same elements.  A live page that moves a label by
  its `data-body` should use `querySelectorAll`, since a layered chart
  carries one copy per layer.
- Changed: `label_scale` is checked.  A value that is not a positive number
  raises a template error naming the argument; it used to render 0px
  labels for a zero and blank the panel with a TypeError in the log for
  text.  Text that reads as a number (`label_scale='0.8'`) is accepted.
- Fixed: the times a satellite reports were built in the wrong units
  context.  A pass is searched across the orbital elements' seven-day
  validity window, so the pass times routinely name an instant one to seven
  days out; they were built as `ephem_day`, "an instant within the current
  day", whose default format is time only.  A pass three days away did not
  merely lose its date -- it read as tonight.  They are now `ephem_year`,
  which is what every other multi-day instant this extension reports
  already used.  Six tags: `rise`, `culmination` and `set` on both
  `next_pass` and `next_visible_pass`, and the satellite's own `rise`,
  `transit` and `set`, which come off the same pass list.
- Fixed: the ISS pass recipe in the manual could not be used.  It opened
  `#set $pass = ...`, and `pass` is a Python keyword, so Cheetah refused to
  compile the template: a reader who pasted the recipe got a report that
  generated nothing and said why only in the log.  The snippet now uses
  `$iss_pass`.  A new audit compiles every Cheetah block the manual
  publishes, which is a different question from the existing audit that
  evaluates their tag chains -- every chain in that recipe resolved.
- New in the manual: "How far away a time can be" in Values, units and
  types, which says which contexts these tags use and how to restyle them.
  The ISS recipe and the tag index say so at the point of use.

## 2.4 (2026/09/08)
- ACTION REQUIRED, and only on a station that uses the `$sky_page` panels
  WITHOUT this extension's almanac registered: the sky dome now renders
  empty there.  With PyEphem installed such a station previously got a
  partial dome -- the sun, moon and planets placed correctly, but no stars
  and no constellation figures -- and this release declines to draw it,
  because `$sky_page.can_draw()` is a published contract meaning "the
  dome, the pass chart, the satellite rows, the equation of time and the
  moon's apsides come back empty", and an embedding skin that gates on it
  must be able to trust that.  Register the almanac and the full dome
  returns, stars and all: put `user.wxskyfield.WxSkyfield` in
  data_services and a `[Skyfield]` section in weewx.conf, which is what
  installing this extension does.  A station running the almanac -- which
  is every normal install -- is unaffected.
- Fixed: where a skin uses the `$sky_page` panels but this extension's
  almanac is not registered, panels threw instead of declining.  The sky
  dome wrote a `TypeError` into the log for every dome on the page, every
  report cycle; on a station without PyEphem either, ten more panels wrote
  an `AttributeError` apiece.  The report finished normally each time, so
  the only sign was a page that looked empty.  Each panel now comes back
  empty below the almanac it requires -- which is what
  `$sky_page.can_draw()` has advertised since 2.3.4 -- and weewxd's log
  says so once per process rather than once per panel per report cycle,
  naming what is missing and how to install it.  A new troubleshooting
  section, "Some `$sky_page` panels are empty", covers the symptom.
- Fixed: the bundled Sky page failed to render at all, with `cannot find
  'moon'`, on a station with neither this extension's almanac nor PyEphem.
  Its moon card read `$almanac.moon.set` directly, where a template cannot
  guard it; the line is now `$sky_page.moonset_html($almanac)`, which
  renders the same text wherever it rendered before and nothing where the
  almanac has no moonset to give.
- Nothing changes on a station running the Skyfield almanac: every panel
  computes and draws exactly as before.
- Every mark in an SVG panel now carries a CSS class naming its role -- a
  star dot is `sky-fill-ink`, Mars's bar is `sky-fill-body-mars` -- and
  each panel carries the palette it was asked for as CSS defaults of zero
  specificity rather than as colors written onto each mark.  A skin that
  does nothing renders exactly as before, and a skin that writes one rule
  repaints that role everywhere.  This is what a per-reader light/dark
  switch needs: the SVG is written once per report cycle, and the reader
  may flip themes hours later.  The full class list is in the manual, on
  the panels page, and is a published contract like `can_draw()`.
- Both plates now write the casing element under the marks that cross the
  twilight bands.  The night plate needs no casing and still paints none --
  nothing about the dark page changes -- but the element has to be there,
  because markup a plate declines to write is markup a reader who flips to
  the light theme can never get back, and that casing is what carries 2.3's
  contrast work.
- Both plates' dome gradients now ramp through the same three stops.  A
  gradient stop's position is markup rather than styling and so cannot
  follow a theme switch; the light plate's new middle stop is its own
  ramp's color at that position, so the dome looks as it did.
- The light plate no longer defines a color for Pluto.  No panel has ever
  drawn Pluto -- the charts plot the classical planets, Mercury through
  Neptune -- so the value painted nothing while making the contrast audits
  report on a mark that does not exist.  `$almanac.pluto` is untouched and
  complete, as are the other tags.
- The chip, satellite and table swatches follow a theme too.  Those are
  HTML rather than SVG and cannot carry their own `<style>`, so their color
  still rides inline -- but as the custom property `--sky-dot` rather than
  as `background` itself, which an inline value would have made immovable
  by any stylesheet rule.  `sky.css` reads the variable, and every chip and
  table body row now carries `data-body` naming its body, so a skin can aim
  a rule at the body rather than at translated text.  A skin that copies
  rules from sky.css piecemeal needs its new `.dot` rule, or its swatches
  lose their color.
- Fixed: two sky domes on one page collided on their gradient's id, so the
  second one painted its sky with the first one's gradient -- a light dome
  placed after a night dome drew a navy sky under light-plate stars.  The
  charts' gradient and clipPath ids now end in the plate name.  This
  predates 2.4 and needed a page that draws two domes, which nothing
  shipped here does; it matters now because restyling makes that page worth
  building.
- Stations running weewx-celestial want celestial 9.1 alongside this
  release: install both, then restart WeeWX.  Celestial's live dome reads
  how the station drew the pass marker in order to flip it between its
  sunlit and in-shadow looks, and before 9.1 it read that from the marker's
  `fill` and `stroke` attributes, which this release replaces with classes.
  With only one of the two installed the dot stops flipping until the other
  arrives -- nothing else on either page is affected.
- For skins that READ the panels' markup: the paint attributes have moved to
  classes, marks that already carried a class now carry the role class
  beside it, and the charts' gradient and clipPath ids have gained a plate
  suffix.  Two things to check, and grep the whole tree rather than only the
  code you ship -- a consumer's tests are where its picture of this markup
  is written down.  Test assertions on any of the above need loosening.  And
  live JavaScript that reads a mark's DRAWN paint -- `getAttribute('fill')`,
  to learn what color the station drew it in without hard-coding a palette
  -- now reads null, silently: use `getComputedStyle(el).fill`, or read the
  role classes, where a mark's sunlit and shadowed forms are the same pair
  of roles exchanged.  The consumer hooks are untouched -- `data-body`,
  `data-sunlit`, `data-bright`, `data-dome-ts` and the
  `dome-body`/`dome-track` classes are exactly as they were.
- Three label contrast fixes, two of them on the paper plate and one on
  the dark one.  The moon's times on The Sun's Path took the moon dot's RIM
  color, which is right for a 1px edge on a pale disc and measured 2.09:1
  as 10px text on the civil twilight band; the hour numbers that follow the
  arc down through the bands took the panel-surface gray, 1.03 on the paper
  plate's astronomical band AND 3.59 on the DARK plate's day band.  Nothing
  clears all five bands by color alone -- not the plates' grays, not their
  inks, not black -- so these labels now read against a casing of their own
  where the plate has one, exactly as every other mark over those bands
  already does, and against the dark plate's ink where it does not.  The
  dark page's sun-path hour numbers are therefore lighter than they were:
  a visible change to the default look, and the only one in this release.
  Reported by a consuming skin.
- The paper plate's brass moves from #B45309 to #A44A08.  Brass carries the
  satellite names and pass times INSIDE the dome, where it measured 4.44
  against the gradient's middle and 4.25 against its rim; the new value
  reads 5.22 and 4.99 and is the same hue.  Every brass mark and label on
  the light theme is a shade darker.
- The chart contrast audit now measures every label the charts draw, on the
  ground each one actually lands on, read out of the rendered SVG at two
  latitudes.  It had graded three label classes of the chart's nine, all of
  them on the dome, which is how both defects above shipped -- and widening
  it turned out to need fixing twice, because the audit's own list of what
  to grade was written out a second time inside the test.
- The panels' markup grows about 13% (about 7% after compression) for the
  classes and their defaults.  Each panel defines both paint channels of
  every role it uses, so a consumer that inverts a two-state mark by
  exchanging its role classes -- the documented way to flip a satellite
  between its sunlit and in-shadow looks without naming a color -- always
  lands on a rule rather than on the SVG initial.  Nothing else about page generation or
  its cost changes.

## 2.3.5 (2026/08/30)
- The install no longer looks hung while it downloads orbital elements.  It
  now says what it is fetching -- satellite elements from CelesTrak, comet
  elements from the Minor Planet Center -- before each download rather than
  after it, so the wait explains itself.
- An install no longer refetches elements the station already has and that
  are still current: a cached file younger than the interval weewxd itself
  refreshes on (three hours for satellites, two days for comets) is left
  alone.  A reinstall, or an upgrade over a running station, therefore
  usually makes no network request at all and finishes as quickly as any
  other extension install.
- A satellite CelesTrak does not know is now reported as something to fix
  rather than as something weewxd will retry: the message names the
  satellite and its NORAD number and points at `[[Satellites]]`, because a
  mistyped catalog number fails identically for ever.  Genuine network
  failures still say weewxd will fetch the elements itself, which is true.
- One satellite's failed fetch no longer skips the satellites after it in
  the list.

## 2.3.4 (2026/08/30)
- The `[Skyfield]` stanza a fresh install writes into weewx.conf explains
  itself.  Every option now arrives with a comment above it saying what it
  does, where the installer used to write bare `key = value` lines; the
  `[[SkyfieldReport]]` stanza gains the same.  `satellite_downloads` and
  `comet_downloads` are written COMMENTED OUT, with their default shown:
  neither is a setting so much as a choice of default, and a live value
  freezes that station on today's answer for ever, because an upgrade
  fills in absent keys only and never rewrites one.  Left commented, the
  extension's own value governs -- including a better one a later release
  might bring.  `enable`, `[[Satellites]]` and `[[Comets]]` stay live:
  the first is the switch you came for, the other two are content to edit.
  Existing installs are untouched -- this is what a FRESH install writes,
  and the stanza already in your weewx.conf is never rewritten.
- New for embedding skins: $sky_page.can_draw(), True when the Skyfield
  almanac is registered and the page can draw the sky, False on a lesser
  tier -- the same test dome_svg stands on, without drawing anything.
  weewx-celestial 9.0 gates the panels it places beside the dome on it,
  so a page showing only a satellite roster or the pass chart no longer
  has to draw a dome to learn whether it could.  Public contract, like
  satellite_names().

## 2.3.3 (2026/08/16)
- Comets work on Skyfield 1.47 through 1.50 again.  On those versions a
  configured comet's rise, set and transit tags raised "non-broadcastable
  output operand with shape (3,1) doesn't match the broadcast shape
  (3,3)", and on the Sky page that emptied Rise & Set, the body table and
  the body chips -- three panels blank, three errors per report cycle.
  The cause was upstream: through Skyfield 1.50 the two-body propagator
  discarded the time axis when asked for a position at a time array of
  length one, and the rise finders re-evaluate a body at exactly the
  times they found, so any search window holding a single event tripped
  it.  Positions were never affected, which is why the dome and the sky
  charts drew their comets correctly throughout.  Skyfield 1.51 fixed it;
  this release repairs the shape itself, so the comet tags no longer
  depend on which Skyfield is installed.  Reported by hathawaydave
  (issue #7) on Skyfield 1.48.

## 2.3.2 (2026/08/15)
- The pass chart's arc states the pass's own window: the
  `<g class="dome-track" data-body="…">` element the consumer contract
  already names now carries `data-rise` and `data-set`, the pass's rise
  and set as epoch seconds -- the chart saying when the pass it depicts
  begins and ends, the way the dome fragment declares its own epoch.
  weewx-celestial's live sweep needed it: it judged the chart against
  the loop feed's next_visible_pass, which rolls on to the FOLLOWING
  pass moments after this one sets, so a mark that had just ridden the
  arc to its end was put back at the culmination -- mid-arc, under a
  header naming the finished pass -- for up to the refetch interval.
  With the chart's own times in hand that page (8.3.3) hides the mark
  the moment the pass is over, whether or not it was watching when it
  ended.  Nothing on this extension's own pages changes; the Sky page
  renders exactly as before.

## 2.3.1 (2026/08/15)
- Two French phrases on the satellites panel read idiomatically: a pass's
  highest point is a verb phrase, "culmine à 19°", where the file had the
  bare noun "culmination 19°".  Both strings are shared verbatim with
  weewx-celestial, and Jacques Terrettaz caught them there in a full
  re-read of that skin's French.

## 2.3 (2026/08/14)
- ACTION REQUIRED, only if a skin of yours passes palette='classic-night'
  or palette='classic-light' to a $sky_page panel: those two palettes are
  gone.  The names still render -- they now draw the current 'night' and
  'light' plates, and each logs one warning naming its replacement -- so
  nothing breaks, but the pre-1.5 body colors they carried are no longer
  available.  A classic value in the report's own theme option is treated
  the same way, warned about and drawn as dark or light; that was never a
  legal theme value and used to fail the page.  The classic palettes
  existed for a very short time before 1.5 shipped, and keeping them meant
  every later contrast fix had to be argued twice, the second time on a
  plate whose premise was that its colors could not move.
- Three panels are readable on a light-themed page: Rise & Set, The Sun's
  Path and The Solar Year.  Every mark they carry -- each body's
  above-horizon bar, the transit ticks and the "now" line, the sun's and
  moon's arcs, the horizon line and hour dots, the sunrise/sunset/solar-noon
  traces and the today line -- is drawn over the twilight bands, and on the
  paper plate each took a color chosen for a panel surface and disappeared
  into the band beneath it: Mars measured 1.01 to 1, Mercury 1.04, Pluto
  1.06, the "now" line 1.20, the sun's own arc 1.21 and the moon's 1.10.  A
  body's color says which body it is and cannot also be chosen to hold up
  against five twilight depths, so the contrast now comes from around each
  mark instead -- a casing beneath it, an outline on it where the shape can
  carry one, and, for a line, the plate's darker edge color in place of a
  pale fill.  Every mark reads at 3.59 to 1 or better on both plates.  2.2
  fixed the gridlines that cross these bands; this is the same defect on
  the data they cross.
- On the dark theme the same panels gain a hairline rim on their bars.  It
  is what lets the audit hold for any future body color rather than for
  today's, and at page scale it is not a restyle -- but it is a change to
  the default look, and a reader comparing screenshots deserves to know
  where it came from.
- The manual shows the light theme.  `theme = light` has been an option
  since 1.15 and every image in the manual was the dark page, so the one
  way to see what the option does was to set it; the Sky page chapter now
  carries the same page on the paper plate, and the theme option links to
  it.
- The manual documents `$sky_page.theme()` and `$sky_page.palette()`.
  They are how a skin embedding the panels offers both plates -- they read
  the theme option from the EMBEDDING report's own stanza, so a skin adds
  one option and writes no resolving logic -- and they had never been
  written down anywhere, on the page whose whole subject is embedding.
  Panels in your own skin now covers them, including resolving the pair
  once per page rather than per panel call.
- Every screenshot in the README and the manual is 2.2's drawing.  The
  sky dome, the sample Sky page and the panel shots now show the
  gridlines and lifted labels 2.2 gave them, and the Dutch, Spanish and
  Danish sample pages -- which had not been re-shot since 1.15 to 1.17 --
  show the current page in each language.  The single-column phone shots
  of the Spanish and Danish pages are gone; the full-width ones carry
  the same point.
- The caption under the animated Tiangong pass says what the animation
  shows.  It had the satellite entering Earth's shadow "still overhead",
  which put the moment at the top of the sky; the marker actually inverts
  a third of the way across, still climbing, and then crosses the exact
  center of the dome already dark.  README, home page and the
  Live-updating pages chapter.

## 2.2 (2026/08/14)
- The Sky Dome and Next Visible Pass charts are easier to read on both
  plates.  The altitude rings and the cross through the zenith were drawn
  in the panel border color, invisible against the dome (1.07:1); they
  have their own color now.  Star names, the 30/60 degree marks and the
  constellation names are lifted to 4.5:1 on the dark-sky dome -- while
  the sun is up the chart dims its star field on purpose, those stars not
  being visible -- and Mars, the one planet dot
  under 3:1, is a little brighter.  The constellation figures stay
  recessive on purpose -- bright enough to pass, they read as a net over
  the sky rather than figures in it.
- The Ribbons, Sun Path and Day Length panels get their gridlines back
  too.  Their hour, altitude, azimuth and month rules are drawn over the
  twilight bands rather than on the panel surface, and had taken the same
  panel border color the dome's rings did: 1.02 to 1.15 to 1 on the night
  plate, present and correct and invisible.  They now take a color of
  their own.  On the light plate no single color can do the job -- those
  bands run from a dark blue to nearly white, a wider range than one line
  color can straddle -- so each rule there is drawn over a pale casing and
  reads against that instead, the way a road on a map stays legible over
  land and water alike.

## 2.1.3 (2026/08/13)
- Fixed: on WeeWX 5.2, every tag that carries a display name --
  `$almanac.<body>.label`, `.constellation.label` and
  `$almanac.next_meteor_shower.label` -- reported an error instead of a
  name, and the Sky page, which uses them for its body names and its
  constellation figure labels, failed with them.  Those names come from
  the report's [Almanac] section, which WeeWX only hands to an almanac
  from 5.3 on.  They now fall back to the English and Latin names, which
  is what 5.3 gives them anyway when a report translates nothing.  The
  5.2 floor stands.  Found by way of bellrichm's report against
  weewx-loopdata (its issue #15).
- Translating body, constellation and meteor shower names is now
  documented as needing WeeWX 5.3; the manual and the README had called
  the Sky page "fully translatable" without qualification.  Computed
  values, moon_phases, and the [Texts], [Units] and [Labels]
  translations are unaffected on 5.2.
- A countdown chip for something happening today now says when.  "today"
  alone is the least a chip ever tells you, at the moment interest in it
  is highest -- it does not say whether the event is still ahead -- and
  the clock time is the only fact the chip is not already carrying, since
  the line above it is the date.  The new-moon chip on the morning of an
  eclipse now reads "today at 11:14".  Suggested by Jacques Terrettaz,
  following his report of the day-count bug fixed in 2.1.2 (issue #6).
  The string is a single translatable phrase with a {time} placeholder,
  so a translation chooses its own word order, and it ships in all nine
  bundled languages.

## 2.1.2 (2026/08/12)
- Fixed: a countdown chip disagreed with its own date.  An event later
  today read "in 1 day" beside today's date -- Jacques Terrettaz saw it
  on the morning of the 2026-08-12 partial solar eclipse, and on that
  day's new moon (issue #6).  The day count was computed by rounding
  elapsed seconds up, which calls anything still ahead of the clock a
  whole day; rounding down instead would only move the disagreement to
  the other side of midnight, calling an event at 00:30 tomorrow
  "today".  The count is now the difference between the two local
  calendar dates, which is how a reader counts days off the date the
  chip is already showing, and cannot contradict it.  It is also right
  across a daylight-saving change, where 23 and 25 elapsed hours are
  both still one day.  Jacques diagnosed this and proposed the fix.
  The satellite panel's pass rows, which carry a date too, get the same
  count: a pass 30 hours out is tomorrow, not in two days.  Below a day
  those rows keep their finer "in 2 h" / "in 20 min" resolution.
- The download's size is no longer stated as a total.  The README and
  the Installation page each named a figure for the whole zip, and it
  went stale every release that changed a screenshot -- it was wrong
  three times in a month.  Both pages now name only the two bundled
  files that make the download large, the DE421 ephemeris and the
  complete Hipparcos star catalog, whose sizes are fixed, and leave
  the total and the screenshots' share unnumbered.  The two pages had
  also drifted apart from each other on the ephemeris, one counting in
  binary megabytes and the other in decimal; they now agree, in the
  decimal megabytes the releases page reports.  A test reads the
  bundled files' real sizes and fails if a documented number stops
  matching, if the sentence carrying it is reworded away, or if a
  total download size creeps back into the prose.

## 2.1.1 (2026/08/12)
- Fixed: on a narrow screen the Sky page opened with the Equation of
  Time panel instead of the dome.  Below the 1159px breakpoint the
  page's two columns dissolve into one and the panels are resequenced
  by CSS `order`; the Equation of Time panel, new in 2.1, was never
  given a number, so it took the default of 0 and sorted ahead of
  everything else.  It now sits where the wide layout puts it, after
  Day Length and before the lunation panel, and a test asserts every
  panel carries an order -- the next new panel cannot repeat this.
  Reported by Paul R Anderson, with the diagnosis and the fix
  (issue #5).
- The user manual is rebuilt.  It goes from seven pages to seventeen,
  on a real sidebar with full-text search, and gains the pages it was
  missing: Configuration (every option in one place, gathered from the
  three pages that each held part of it), Tag index (all 125 tags this
  extension serves, A to Z, with each one's type, units and the release
  it arrived in), Values, units and types (degrees vs radians, the
  ValueHelper twins, and the .raw trap that silently rescales a
  duration), Recipes (paste-able template snippets), Accuracy and
  conventions, Upgrading, Live-updating pages, Performance, Glossary
  and Troubleshooting.  Nothing was dropped along the way: the result
  cache, the differences from PyEphem and the DE421 rationale moved to
  pages of their own, and Known Skyfield Issues is now a section of
  Troubleshooting, with its old URL redirecting there.
  Every page carries a link to the project on GitHub, and the theme's
  own advertisement is gone from the footer.
- The Sky page's credit line now names the sources of the data it
  draws: CelesTrak for satellite orbital elements (when satellites are
  configured), the Minor Planet Center for comet elements (when comets
  are), and the International Meteor Organization for the shower list.
  Both new strings are translated in all nine bundled languages.
- The README is a front door rather than a second copy of the manual.
  It keeps the description, the highlights, installation, credits and
  licensing, and links to the manual for the detail it used to
  duplicate -- one place for each fact instead of two that drift apart.
  The description now introduces the Sky page -- what it is, where it
  is published and that it redraws every report cycle -- instead of
  dropping the screenshot in unexplained, as does the manual's home
  page, and a row of buttons at the top goes to the manual, the
  current release's zip and the issue tracker.  The ready-to-paste
  block of famous comets moved to the manual's Configuration page.
- Skins that embed the Sky panels: the panels page now documents
  $sky_page.footer_html(), which it had never covered.  That is the
  credit line -- and it carries the ESA acknowledgment that showing
  Hipparcos data requires -- so an embedding page should include it.
- The Translations page now says who translated what.  A per-language
  table gives each of the eight bundled translations its file and its
  status, crediting Gert Andersen for the Danish, Christian (peters77)
  for the German review and Jacques Terrettaz for the French -- named
  until now only in the README -- and saying plainly which files are
  still awaiting a native speaker.  Each review is dated to the release
  it covered (1.14, 1.15, 1.17), because the strings added since --
  satellites in 2.0, comets and meteor showers in 2.1 -- are complete
  and tested but not yet read by a native speaker; the page says so
  rather than implying the whole file was reviewed.  The page also
  stops calling the count nine: eight translations ship, beside
  lang/en.conf, which is the reference dictionary rather than a
  translation.
- The test suite keeps the manual and the code in lockstep.
  Twenty-four audits now fail when the two disagree: a served tag
  missing from the tag index, a broken internal link or anchor between
  manual pages, a [Skyfield] option or a Sky page default that does not
  match what the code actually reads, a documented option nothing reads,
  an undocumented $sky_page panel, a translation dictionary that has
  drifted from lang/en.conf, an installer default the docs quote
  wrongly, a documented constant -- the refresh intervals, the element
  age limit, the visible-pass altitude -- that no longer matches the
  code, a manual URL written in a form GitHub Pages does not serve, a
  page missing its title or its link line, a broken README button, a
  language table that has drifted from the shipped lang files, and
  a recipe whose tag chain no longer evaluates.  Documentation drift is
  a test failure now, rather than something a user finds.

## 2.1 (2026/08/10)
- ACTION REQUIRED (isolated networks only): 2.1 adds this extension's
  second runtime download.  With comets configured -- the installer
  configures Halley and Hale-Bopp -- weewxd fetches the Minor Planet
  Center's comet elements (one ~160 KB CometEls.txt covering every
  comet with a current orbit) from minorplanetcenter.net at install
  time, at any startup that finds the file missing or stale, and then
  about every two days, on a worker thread that never blocks reports.
  Set comet_downloads = false in the [Skyfield] section of weewx.conf
  to fetch nothing, ever; [[Comets]] still works in that mode if you
  maintain the element file yourself -- the README's Comets section
  has the air-gapped story.  Stations that do nothing get working
  comet tags out of the box.
- The almanac serves comets.  [Skyfield] [[Comets]] maps tag names to
  Minor Planet Center designations -- the installer writes the two
  comets everybody knows, halley = 1P and hale_bopp = C/1995 O1 (the
  1997 great comet, now ~49 AU out and receding; dec -85, so it never
  rises from northern stations and costs a northern dome nothing) --
  and each entry serves the full planet-style surface: rise/set/
  transit and the whole `next_`/`previous_` family, alt/az and every ra/dec
  flavor, distance/distance_from_sun (and the raw AU floats),
  elongation, visible, illumination, constellation, and mag.  The value
  is the designation as the MPC file prints it (12P, C/2023 A3,
  fragments named explicitly as C/1947 X1-B), matched after case and
  whitespace normalization only.  There is deliberately no pass
  machinery -- a comet rises and sets daily, like a planet -- and comet
  tags never fall through to PyEphem, which has no comets.  Elements
  are the MPC's CometEls.txt, ONE ~160 KB file for every comet with a
  current orbit, cached as wxskyfield_comets.txt beside the satellite
  TLEs: fetched at install, at any startup that finds it missing or
  stale, then about every two days on a worker thread -- written
  atomically, the old file kept on any failure, backoff on retry --
  and comet_downloads = false fetches nothing, ever (the satellites'
  air-gapped story, one file to maintain by hand).  A comet the MPC
  drops from the file serves honest N/A tags with a once-per-crossing
  warning, never an error; elements_epoch and elements_age stay live
  as diagnostics, and there is no age cutoff -- two-body elements
  degrade gracefully over months, so positions are documented as
  where-do-I-look accuracy, with the engine's per-tag caches
  invalidated the moment the element file refreshes.  mag is the MPC
  g/k total magnitude with a documented caveat: comets are notorious
  for deviating from it.  On the Sky page's dome a risen configured
  comet is a labeled diamond with a small tail pointing anti-sunward
  (as comet tails do; radially outward on the sun-centered orrery) --
  solid brass when plausibly naked-eye (magnitude 6.0 or brighter), a
  hollow ring when fainter, the satellite-in-shadow convention -- with
  the magnitude in the tooltip,
  comet_names() joining satellite_names() as a public contract,
  data-bright joining data-sunlit as an embedding hook, and the footer
  crediting the Minor Planet Center.  The orrery plots configured
  comets too -- a diamond at the comet's CURRENT sun distance on the
  panel's log scale, at its heliocentric longitude, marker only (an
  eccentric orbit does not draw as a circle), true distance in the
  tooltip -- the panel that shows a news-cycle comet falling sunward
  across report cycles, horizon or no horizon.  Comets ride the rest
  of the page's roster panels as well: a row in the almanac table, a
  brass-dotted chip in the rail (whose eyebrow then reads "Sun,
  Planets & Comets"), and a brass bar on the rise & set ribbons --
  each honestly absent when the comet has no elements, and magnitude
  shown as a dash when the MPC row carries no g/k parameters.  And
  one tag of the comet's own: $almanac.halley.perihelion, the time of
  perihelion passage straight from the MPC elements (it can honestly
  lie in the past -- Hale-Bopp's says 1997); the header's countdown
  row shows it only when it lies ahead within a year, the news-cycle
  chip, while Halley's 2061 date stays quiet until its time comes.
  Strings translated in all nine bundled languages.
- The almanac knows the dozen major annual meteor showers (the IMO
  working list, Quadrantids through Ursids).  Each peak is anchored to
  the SUN'S ECLIPTIC LONGITUDE, the way meteor astronomy states it --
  the Perseids peak when the sun reaches 140.0 degrees, whatever the
  calendar says -- so every year's peak instant is computed from the
  ephemeris, never looked up, the table needs no annual maintenance,
  and the solver reproduces skyfield's own equinox instant to the
  second.  $almanac.next_meteor_shower always serves the shower next
  ahead, as plain attributes: .name (stable English data), .label
  (translated via [Almanac] [[MeteorShowers]] -- a closed named set
  like the constellations, tables in all nine languages), .peak,
  .zhr, .radiant_ra/_dec with the live refracted .radiant_alt/_az,
  and .parent, the body whose debris it is (the Perseids are comet
  109P/Swift-Tuttle's trail; the Eta Aquariids and Orionids are both
  Halley's).  $almanac.active_meteor_showers lists every shower whose
  activity window contains the almanac's time, each with its own
  apparition's peak, honestly kept even when already past.  The Sky
  page's countdown row always carries the next shower with the moon's
  peak-night illumination as the interference judgment ("Perseids --
  Aug 12 -- in 4 days -- moon 0%": the 2026 peak lands on a new moon,
  a dark-sky year), and while a shower is active the dome marks its
  radiant with a rayed glyph -- meteors stream outward from that
  point -- ZHR and peak date in the tooltip.
- New unit-aware distance tags for every body, stars included:
  `$almanac.<body>.distance` (from Earth -- mirroring the satellites,
  whose .distance is likewise the distance from the observer) and
  .distance_from_sun are ValueHelper twins of the raw AU floats
  earth_distance/sun_distance -- "1.8588 AU" by default in every unit
  system, converting on ask ($almanac.moon.distance.km,
  $almanac.mars.distance.mile).  The astronomical_unit unit registers
  with WeeWX in its own group, group_distance_astronomical, so [Units]
  [[Groups]]/[[StringFormats]]/[[Labels]] entries can restyle the whole
  family (default format %.4f, default label " AU").  A star whose
  catalog record has no measured parallax has no known distance: its
  twins report N/A rather than a fictitious number.
- `$almanac.<body>.illumination` is the ValueHelper twin of the raw
  percent-illuminated float phase (and of the moon's moon_fullness
  alias): the same value in group_percent, honoring the report's
  percent formatting.  mag keeps no twin, deliberately: a magnitude
  is a unitless number, there is nothing to convert or label.
- The moon serves its apsides: $almanac.moon.next_perigee,
  .previous_perigee, .next_apogee and .previous_apogee are the times
  of the moon's closest and farthest approach -- the supermoon
  machinery.  The extremum is searched on the geometric
  center-to-center distance, the definition the published apsis
  tables (Meeus; Espenak) use, reproducing them to the minute; the
  results are cached like the almanac's other event tags, and near
  the edges of the ephemeris span the tags report an honest N/A.
  Moon only: no other served body orbits the observer, so any other
  body raises a clean per-tag error.
- Solar time and the equation of time: $almanac.solar_time is the
  local apparent solar time -- what a sundial reads -- as an angle in
  decimal degrees like sidereal_time (180 is solar noon),
  $almanac.solar_angle its unit-aware twin, and
  $almanac.equation_of_time a signed duration ValueHelper: apparent
  minus mean solar time, positive when the sundial runs ahead of the
  clock -- the USNO sign convention, noted in "Differences from
  PyEphem" since published sources disagree on the sign.  Values agree
  with Meeus within a few seconds across the year.
- The Sky page charts the equation of time: a new Equation of Time
  panel beside the Solar Year chart -- sundial minus clock for every
  week of the year, sampled at the analemma's own instants (local
  standard noon), the classic double-humped curve on a fixed
  +/-18-minute frame, the brass point labeled with today's value --
  its own standard-noon evaluation, since snapping to the weekly grid
  would mislabel the seconds-precision value by up to ~90 seconds near
  the December solstice.  The analemma's brass marker gets the same
  fix: today's own noon sun on the figure-eight, where it sat up to
  3.5 days along the locus at the nearest weekly sample before.
  Served by the new $sky_page.eot_svg for embedding skins;
  translated in all nine bundled languages.
- Earth's own apsides are tags: $almanac.next_perihelion and
  $almanac.next_aphelion (with `previous_` twins), top-level like
  next_solstice -- the closest and farthest approach to the sun, early
  January and early July, the same geometric-extremum machinery as the
  moon's apsides and matching the published instants within a minute.
  Built on celestial's ask, for its countdown row's fifth windowed
  guest.
- The supermoon rule is a tag: $almanac.next_supermoon is the instant
  of the next full moon falling within a day of perigee, searched
  forward full moon by full moon -- the engine's single copy of the
  definition, which the Sky page's callout reads instead of
  re-deriving, and the one field a live page's supermoon countdown
  needs.
- The Sky page's lunation panel gains an apsis footer: the quiet
  next-perigee/next-apogee line, topped by a brass Supermoon callout
  whenever the next full moon falls within a day of perigee.  Like
  the satellite pass cards, the callout is anticipation -- it appears
  ahead of the event and leaves with it.  Served by the new
  $sky_page.moon_apsides_html for embedding skins; translated in all
  nine bundled languages.

## 2.0 (2026/08/08)
- ACTION REQUIRED (isolated networks only): 2.0 is this extension's
  first release that downloads anything at runtime.  With satellites
  configured -- the installer configures the ISS and Tiangong -- weewxd
  fetches each satellite's orbital elements (a ~200-byte TLE) from
  CelesTrak at install time, at any startup that finds them missing or
  stale -- a satellite added to weewx.conf is live seconds after the
  restart -- and then about every three hours, on a worker thread that
  never blocks reports.  Set satellite_downloads =
  false in the [Skyfield] section of weewx.conf to fetch nothing,
  ever; [[Satellites]] still works in that mode if you maintain the
  element files yourself -- the README's Satellites section has the
  air-gapped story.  Stations that do nothing get working satellite
  tags and pass predictions out of the box.
- The almanac tracks earth satellites.  [Skyfield] [[Satellites]] maps
  tag names to NORAD catalog numbers (iss = 25544; the one list drives
  both the tags and the fetch list), and each entry serves the usual
  position surface -- $almanac.iss.alt/.az/.ra/.dec, their unit-aware
  siblings, .distance (slant range), .sunlit -- plus the pass family,
  first of its kind in WeeWX: $almanac.iss.next_pass and
  .next_visible_pass, each with .rise/.culmination/.set,
  .max_altitude, .rise_azimuth/.culmination_azimuth/.set_azimuth
  (compass ValueHelpers, .ordinal_compass renders "WSW"), .duration
  and .visible.  Visible means sunlit while your sky is dark (sun
  below -6 degrees) at some moment of the pass, peaking at least 10
  degrees up; a pass is a geometric horizon crossing and
  $almanac(horizon=10).iss.next_pass reuses the existing horizon
  argument; an in-progress pass IS next_pass until it sets.  For a
  satellite, .rise/.transit/.set are the next occurrence from the
  almanac's time, transit meaning culmination.  `sat_<norad>` is an
  alternate spelling for a listed satellite, mirroring `hip_<number>`.
  Elements whose epoch is more than seven days older than the almanac
  time are never used: every tag honestly reads "N/A" rather than
  reporting confidently wrong pass times (one log warning at the
  crossing, one at recovery), and the always-live diagnostics
  .elements_epoch and .elements_age say why.  On a failed fetch the
  old file is kept and the retry backs off; element files live one per
  satellite, `wxskyfield_sat_<norad>.tle`, in a wxskyfield directory
  under SQLITE_ROOT, and survive restarts (weectl extension uninstall
  does not remove them).  Deliberately absent: an apparent-magnitude
  tag (brightness models are hand-wavy; sunlit and max_altitude are
  served honestly instead).
- Live-updating pages want the companion releases shipped alongside
  2.0: weewx-loopdata 6.9 or later -- earlier versions could cache a
  temporarily-unavailable satellite field's "N/A" until the day rolled
  over instead of recovering with the elements -- and weewx-celestial
  8.0 or later, built against this release's satellite and dome
  contracts.  The docs' live-updating sections now name both floors
  (loopdata was previously "5.0 or later"), and both sections show what
  the pairing buys: an animated capture of this extension's dome on the
  weewx-celestial page (screenshots/live_dome_tiangong.gif) -- Tiangong's
  July 15 zenith pass, marker inverting to a hollow ring mid-crossing as
  it enters Earth's shadow, replayed through the live page on the
  orbital elements Space-Track archived that day.
- The Sky page shows the anticipation half of the satellites: a
  Satellites panel -- one card per configured satellite with its next
  visible pass, countdown-chip date rolling into "overhead now",
  then "appears WSW / peaks 45 degrees SSW / disappears NE / 6 min" --
  and a Next Visible Pass chart, the soonest upcoming visible pass drawn on
  its own sky: the whole sky as it will stand at the pass's
  culmination, the pass arced across it dashed and time-labeled, rise
  and set times at the endpoints, the satellite's own dot at the peak,
  under a dated head line ("ISS / Sun Jun 22 / 03:11 -> 03:21 / peak
  19 deg").  One chart, one epoch: a future track on the "now" dome
  would cross stars it will never cross and read its undated times as
  tonight's, so the pass gets the per-pass chart convention
  (Heavens-Above's) and the main dome stays strictly the current sky,
  drawing a satellite only as a position dot when one is genuinely
  overhead at generation time.  The pass chart's star field is cut
  off at magnitude 3.5 -- the stars a half-dark pass-watching sky
  actually shows -- and the panel disappears entirely when no
  satellite has a visible pass in the coming week.  The rows are
  honest: no visible pass in the coming week says so, and no usable
  orbital elements says that instead, pointing at the weewxd log.
  Stations with no [[Satellites]] configured render the page exactly
  as before, no satellite section at all.  Embedding skins pick the
  chart up as $sky_page.pass_chart_html (empty string when passless;
  SVG ids distinct from the dome's) and, if copying individual CSS
  rules, need the new .satlab rule (the satellite name label) plus
  .passhead/.passname/.passwhen (the chart's dated head line); the
  panel strings are new [Texts] keys, translated in all nine shipped
  languages, and the satellite display names come from [Almanac]
  (iss = ISS), where the shipped lang files also carry tiangong and
  hst.
- The dome's satellite dot tells sunlit from shadowed: a sunlit
  satellite is the solid brass dot, and one inside Earth's shadow
  inverts to a hollow ring -- the open-symbol convention for
  present-but-not-shining -- with its tooltip ending "in shadow"
  (translated in all nine shipped languages).  On the Next Visible Pass
  chart the peak dot can be that hollow ring: a pass is visible when
  any of it is sunlit in a dark sky, and a morning pass often exits
  Earth's shadow just after culminating, so the chart honestly shows
  the satellite flaring into view mid-sky.  The marker group carries
  data-sunlit="1"/"0" alongside data-body -- part of the consumer
  contract below -- so weewx-celestial's live dome can flip the dot
  live as a satellite crosses the shadow line.
- Every dome mark an embedding skin might reposition carries a
  machine-readable hook: the sun's, moon's and each planet's marks are
  wrapped in `<g class="dome-body" data-body="mars">`, their name labels
  carry the same data-body attribute, and a satellite's position dot
  gets its tag name the same way; the pass arc's group,
  `<g class="dome-track" data-body="iss">`, lives on the Next Visible Pass
  chart, whose marks carry the same hooks as the dome's.  The tooltip
  text is translated and was never a usable selector.  And the
  configured satellite list is enumerable: $sky_page.satellite_names()
  returns the tag names in config order (empty when none are
  configured or the almanac is not registered).  Both are consumer
  contracts -- weewx-celestial's live dome (celestial 8.0) repositions
  marks between report cycles through the hooks and builds its
  satellite roster and live layer from the list -- so they are stable.
- The page's tooltips now answer taps.  Every mark's tooltip is a
  native SVG `<title>`, which browsers show only on hover -- and a touch
  screen has no hover, so on an iPad every tooltip was simply dead.  A
  small dependency-free script, sky.js, installed and copied beside
  sky.css, now shows the same text in a floating chip when a mark is
  tapped: the tap snaps to the nearest mark within 24 CSS px (the
  dome's fainter stars are 1-3 px dots, blunter than any finger), a
  tap on empty sky, a scroll or Escape dismisses it, and mouse users
  keep the native hover tooltips unchanged -- a click now also pins
  the chip.  The two captions that said "Hover any mark" now say
  "Hover or tap", reworded in all nine shipped languages.  Embedding
  skins get the same fix by copying sky.js and sky.css's new .skytip
  rule and loading the script with `<script src="sky.js" defer>` -- the
  panels' markup is unchanged.
- The complete Hipparcos catalog now ships with the extension, as
  wxskyfield_stars.dat.gz -- all 118,218 stars, replacing the ~400
  star excerpt.  Every `$almanac.hip_<number>` tag works out of the box
  (here, and on celestial and loopdata almanac fields), and the Sky
  page's dome is a full sky map for everyone.  If you had downloaded
  hip_main.dat into WeeWX's user directory per the old instructions,
  that copy is now redundant: the extension no longer reads it, and it
  can be deleted.  The release download grows to about 32 MB.
- With the full catalog always present, the dome's defaults change:
  star_mag_limit 2.6 -> 5.0 (roughly 800 stars) and star_label_mag
  1.1 -> 2.5.  The report options remain the escape hatch -- the old
  values restore the pre-2.0 sparse look.
- The [Skyfield] stars option is removed: stars are simply always
  available.  A leftover stars = ... line is ignored with a log
  warning that says so; nothing else changes.
- Complete Italian, Norwegian and Swedish translations ship with the
  skin (Beta, awaiting their native-speaker reviews): lang/it.conf,
  lang/no.conf (Bokmål; no is WeeWX's own code for Norwegian) and
  lang/sv.conf translate the page prose, every panel string including
  the new satellite strings, the body names, moon phases, compass
  points (Swedish spells east O in its compass winds but Ö in
  coordinates -- the file carries both correctly) and all 88
  constellation names, each set as on that language's Wikipedia list
  of the 88 constellations.  Select one with lang = it, no, or sv in
  the [[SkyfieldReport]] section of weewx.conf.  Tests keep all three
  complete the same way they keep the German, French, Danish, Dutch
  and Spanish.
- Docs: the Known Skyfield Issues section in the README and page
  in the user manual now say that Skyfield merged pull request #1140 --
  the fix for the rare benign RuntimeWarning from almanac.py line 339
  (skyfield issue #1114) -- on August 4, 2026, closing the issue, and
  shipped the fix in Skyfield 1.55 on August 7, 2026: upgrading to
  Skyfield 1.55 or later makes the warning disappear.  The docs'
  current-Skyfield-release mentions move from 1.54 to 1.55, which the
  full test suite runs green against.

## 1.19 2026/08/03
- The Sky page's dome draws the constellations: the 88 IAU
  constellations' stick figures, distilled from the Stellarium
  project's "modern" sky culture (data CC BY-SA 4.0), each
  substantially-risen figure labeled with the constellation's name --
  translated through [Almanac] [[Constellations]], the same table the
  .constellation tag reads, so the German page says ORION under Orion
  and FUHRMANN under Auriga.  A setting figure is clipped at the
  horizon rim, planetarium-style, instead of losing limbs star by
  star.  On by default; constellation_lines = false in the
  [[SkyfieldReport]] section of weewx.conf restores the plain dome.
  Suggested by Jacques Terrettaz.
- The bundled Hipparcos excerpt wxskyfield_stars.dat grows from 412 to
  877 records to carry every constellation line vertex, records
  byte-for-byte from the full catalog as always; the line figures ship
  as the new bin/user/wxskyfield_lines.dat.  No full hip_main.dat is
  needed for the figures (and one adds nothing to them).
- The Sky page's footer credits Stellarium ("Constellation figures:
  Stellarium", translated like the rest of the footer) exactly when
  the figures are drawn -- alongside the ESA credit, and gone when
  constellation_lines is off, matching the footer's rule of naming
  only what actually computed the page.

## 1.18 2026/08/03
- The Sky page's dome becomes a full sky map when the full Hipparcos
  catalog is installed: with hip_main.dat in WeeWX's user directory
  (the same install that already enables `$almanac.hip_<number>` tags),
  the dome plots EVERY catalog star down to its magnitude limit --
  automatically, no options needed -- instead of drawing only from the
  ~400 named stars.  Labels stay on named stars; an unnamed star's
  hover tooltip gives its Hipparcos number ("HIP 4427").  The whole
  field is computed in one vectorized Skyfield observe, so the page
  stays cheap: a few milliseconds per render once the catalog scan is
  cached.  Thanks to Jacques Terrettaz for pointing out that bright
  unnamed stars -- gamma Cassiopeiae, the middle of Cassiopeia's W,
  brightest among them -- left holes in the constellations.
- The dome's magnitude cutoffs are now report options: star_mag_limit
  (default 2.6 -- stars at least this bright are plotted) and
  star_label_mag (default 1.1 -- named stars at least this bright are
  labeled), set in the [[SkyfieldReport]] section of weewx.conf.  They
  were constants in wxskyfield_sky.py, editable only by patching the
  source.
- The service now logs a warning for any option in the [Skyfield]
  section of weewx.conf it does not recognize (it has exactly two:
  enable and stars) -- a report option like star_mag_limit landing
  there was silently ignored, and the warning names the right home
  ([StdReport] [[SkyfieldReport]]).
- Docs only: the Known Skyfield Issues section in the README and page in
  the user manual now note that weewx-skyfield's author has submitted
  pull request #1140 upstream, with the fix and a regression test, for
  the rare benign RuntimeWarning from Skyfield's almanac.py line 339
  (skyfield issue #1114).

## 1.17 2026/08/02
- A complete Danish translation ships with the skin, contributed by
  native speaker Gert Andersen: lang/da.conf covers
  the page prose, every panel string, the body names and all 88
  constellations.  Select it with lang = da in the report.  Tests keep
  it complete the same way they keep the German, French, Dutch and
  Spanish.
- The Sky page's dates now follow the report's language.  The three
  strftime date formats (the header date, the countdown chips, the
  panel tooltip dates) are [Texts] keys, so a translation reorders day
  and month -- "2. aug" for Danish and German, "2 aug" for French,
  Dutch and Spanish -- where every language used to get the English
  "Aug 2".  The month and weekday NAMES follow the report's locale as
  before, WeeWX-standard: set lang to a full installed locale (e.g.
  lang = da_DK.UTF-8 -- WeeWX still loads da.conf) to render them in
  the report's language too.
- Docs only: a new "Known Skyfield Issues" section in the README and page
  in the user manual, covering the rare benign RuntimeWarning from
  Skyfield's almanac.py line 339 (upstream skyfield issue #1114).  The
  weewx-skyfield's author diagnosed the root cause and contributed a
  proposed one-line fix upstream; this extension already discards the
  affected NaN event, so reports render complete.

## 1.16 2026/07/31
- ACTION REQUIRED only if a template read `$almanac.<body>.ha` or `.hlon`
  through the PyEphem fallback: both are now computed natively and
  return decimal degrees, like az/alt/hlong -- PyEphem returned radians
  (ha usually wrapped to 0..2*pi).  Drop any math.degrees() conversion.
- A concerted effort to compute everything natively in Skyfield: after
  1.16, everything astronomical the built-in PyEphem almanac ever
  answered is computed natively.  Added:
    - `$almanac.<body>.ha`: the local apparent hour angle, stars included
      ($almanac.rigel.ha).  A plain float in signed decimal degrees --
      0 at transit, negative east of the meridian, the standard
      convention.
    - `$almanac.<body>.hour_angle`: its unit-aware sibling, a ValueHelper
      honoring the report's unit settings and formatting, beside
      azimuth/altitude/hlongitude.
    - `$almanac.<body>.hlon`: PyEphem's own spelling of hlong, decimal
      degrees, the XEphem sun-reports-Earth convention included.
    - $almanac.moon.subsolar_lat: the selenographic latitude of the
      subsolar point, the natural partner of colong, from the same
      Meeus ch. 53 machinery -- a radians float like the librations,
      carrying .degrees.
    - $almanac.moon.moon_phase: PyEphem's raw 0..1 illuminated
      fraction (exactly phase/100; the top-level $almanac.moon_phase,
      the phase NAME, is unchanged).
  What still falls through to PyEphem, deliberately: a_epoch (the
  epoch stamp of PyEphem's astrometric coordinates -- data plumbing,
  not astronomy) and PyEphem's deprecated rise_time/rise_az/
  transit_time/transit_alt/set_time/set_az body attributes
  (rise/set/transit and friends are the supported, native vocabulary).
  With PyEphem installed these still work through the fallback;
  without it they are per-tag errors, never a broken report.  All
  documented under Differences from PyEphem.
- A complete Spanish translation ships with the skin (Beta, awaiting
  native-speaker review -- corrections welcome): lang/es.conf covers the
  page prose, every panel string, the body names and all 88
  constellations, with the moon phases and compass points as in WeeWX's
  own Spanish lang file and the constellation names as in the Spanish
  Wikipedia's Anexo:Constelaciones.  Select it with lang = es in the
  report.  Tests keep it complete the same way they keep the German,
  French and Dutch.

## 1.15 2026/07/30
- A complete Dutch translation ships with the skin (Beta, awaiting
  native-speaker review -- corrections welcome): lang/nl.conf covers the
  page prose, every panel string, the body names and all 88
  constellations, with the moon phases and compass points as in WeeWX's
  own Dutch lang file.  Select it with lang = nl in the report.  Tests
  keep it complete the same way they keep the German and French.
- The French translation drops its Beta label: the native-speaker review
  it was waiting for is complete and confirmed the translation as
  shipped.
- Every PyEphem-shaped radians angle now also carries the same answer in
  decimal degrees: $almanac.moon.parallactic_angle.degrees -- likewise
  the moon's libration_lat/libration_long/colong, Jupiter's cmlI/cmlII,
  Saturn's earth_tilt/sun_tilt, and $almanac.separation(...); .radians
  names the value itself, for symmetry with Skyfield's own angles.  The
  values are unchanged (plain floats in radians, matching PyEphem's
  numeric scale), so existing templates -- including the
  math.degrees($...) idiom -- keep working.  Asked for by a user, for
  the parallactic angle.
- Under the hood, `$almanac.<body>.parallactic_angle` is no longer a bound
  method but the value itself, made callable so the PyEphem-style
  explicit call $almanac.venus.parallactic_angle() keeps working.  The
  parens-free form now also resolves outside Cheetah: a loopdata almanac
  field can read almanac.moon.parallactic_angle.degrees.
- The Sky page gains a theme option ([StdReport] [[SkyfieldReport]]
  theme = dark | light | auto): dark is the night plate and stays the
  default (existing pages are unchanged); light renders the page on
  the panels' paper-atlas plate; auto picks light while the sun is up
  at generation time and dark otherwise -- the page regenerates each
  report cycle, so the flip follows sunrise/sunset within one archive
  interval, still with no JavaScript.  Asked for by a Belchertown user
  (issue #3) whose skin switches themes the same way.
- The Rise & Set caption no longer names its tick's color ("the tick
  across each bar is the transit"): on the light plate the tick is
  navy, not ivory.  Reworded in all three languages.
- Docs: the body lists now say explicitly that there is no
  $almanac.earth -- Earth is the observer, not a served body (PyEphem
  has no Earth body either) -- and point to
  $almanac.sun.hlongitude/hlatitude, which report Earth's heliocentric
  coordinates per the XEphem convention.  (A user tried
  $almanac.earth.hlongitude and found nothing pointing them to the
  right tag.)

## 1.14 2026/07/29
- FIX: on stations whose reports set a [Units] [[Groups]] preference for
  durations or times (e.g. a station-wide group_deltatime = hour, a
  customization some popular skins suggest), every duration on the Sky
  page -- the Daylight line, the almanac table's Up for column, the
  timeline tooltips -- rendered as 0h 00m (reported from the field).
  A WeeWX ValueHelper converts to the report's preferred units when it
  is built, so its .raw value honors those preferences; the panels'
  arithmetic assumed seconds.  The page now pins the unit at every raw
  read (durations to seconds, times to unix epoch), so panels render
  identically whatever the report's unit preferences; formatted times
  already honored them and are unchanged.  Skins embedding the panels
  get the fix for free.
- A complete French translation ships with the skin (Beta, awaiting
  native-speaker review -- corrections welcome): lang/fr.conf covers the
  page prose, every panel string, the body names and all 88
  constellations, with the moon phases and compass points as in WeeWX's
  own French lang file.  Select it with lang = fr in the report.  Tests
  keep it complete the same way they keep the German.
- The German translation drops its Beta label: the native-speaker review
  it was waiting for is complete and confirmed the translation as
  shipped, including the constellation names (the alternatives noted in
  de.conf stay as notes for future contributors).
- Test suite: the moon's PyEphem magnitude-parity check now runs only
  against PyEphem 4.2 or later.  Older PyEphem (e.g. Debian bookworm's
  python3-ephem 4.1.x) uses a cruder lunar magnitude model that reports
  -10.9 where PyEphem 4.2 and Skyfield agree on -8.4, failing the suite
  on such systems (reported in the field).  The moon's own regression
  value stays pinned independently of PyEphem.

## 1.13 2026/07/28
- The constellation a body stands in is now translatable.
  `$almanac.<body>.constellation` still renders the Latin name -- the value
  is the same string it has always been, so templates that compare it and
  loopdata fields that publish it are untouched -- but it now carries the
  other views of the same answer as attributes: .abbr the IAU
  abbreviation, .label the report's translated display name, .name the
  Latin name again.  Translate in the report's [Almanac]
  [[Constellations]] section, keyed by IAU abbreviation ("Psc = Fische");
  an untranslated constellation's .label falls back to Latin.  Works for
  every body and named star, follows each report's own language, needs no
  PyEphem, and the attribute chains work as loopdata fields
  (almanac.mars.constellation.label renders in the language of loopdata's
  target report).  `$almanac.<body>.constellation_abbr` remains as a legacy
  alias for .constellation.abbr.  The Sky page's planet chips ("in Leo")
  now render the .label, and the German lang file carries all 88
  constellations (Beta with the rest of de.conf; alternatives a reviewer
  may weigh are noted in the file); en.conf ships the Latin set as the
  key reference for translators.

## 1.12 2026/07/27
- FIX: on stations running a non-English OS locale, the analemma panel's
  month labels (Jan, Mar, Jun, Sep, Nov) silently vanished -- the months
  to label were picked by comparing strftime('%b') output against the
  English abbreviations.  Months are now picked by number, and the
  labels render in the station's own locale, as the panel's dates
  always have.
- NEW tag `$almanac.<body>.label`: the body's display name, translated by
  the skin.  Add the tag name to the skin's [Almanac] section (the same
  section that holds moon_phases) in a lang file or skin.conf -- for
  example "moon = Mond" -- and $almanac.moon.label renders Mond;
  untranslated bodies fall back to the English name, so a partial list
  is fine.  Works for every body and named star, follows each report's
  own language, and (like constellation) needs no PyEphem.  This opens
  the 1.12 internationalization work.
- The Sky page is now translatable, entirely through WeeWX's own
  mechanisms.  Every string the page renders -- captions, panel labels,
  tooltips, chips, table headers, the footer -- is a gettext-style
  [Texts] key: the English string IS the key, and a report falls back
  to English one string at a time, so a partial translation is fine and
  never blanks a panel.  Body names on the panels follow the [Almanac]
  section (the same source as the new .label tag), compass cardinals
  the report's [Units] [[Ordinates]] directions, and the header's
  hemisphere letters [Labels] hemispheres -- the core-standard sources,
  no invented keys.  The skin ships lang/en.conf, the reference
  dictionary: a test now fails if a rendered string is missing from it,
  or if it carries a string nothing renders, so the dictionary tracks
  the page exactly.  Set the language per report with `lang = <code>` in
  weewx.conf ([StdReport] [[SkyfieldReport]]); month and date names
  already follow the station's OS locale.  Skins embedding the panels
  get all of this through their own report's lang/[Texts] sections.
- German ships with the skin (Beta): lang/de.conf is a complete
  translation of the dictionary (a test keeps it complete, so new
  strings cannot ship untranslated).  Set lang = de in the
  [[SkyfieldReport]] section of weewx.conf.  Beta means the words,
  not the machinery: the translation awaits native-speaker review,
  and a clumsy phrase is the worst it can do -- corrections are
  welcome, as are further languages; a lang file is a self-contained,
  no-code contribution.

## 1.11 2026/07/27
- The Sun's Path panel now marks times on the moon's dashed curve:
  moonrise and moonset get a tick and the time at the horizon crossings,
  the transit gets a tick and time at the apex, and the curve's two ends
  -- the moon's positions at 00:00 and 24:00 -- get dots labeled 00 and
  24 when they clear the plot floor.  Times honor the skin's TimeFormats;
  each mark carries a hover tooltip, the endpoint dots' explaining the
  open curve (below).  Labels dodge the sun's hour labels, and the
  transit label yields to a nearby endpoint label rather than crowd it.
  Skins embedding sunpath_svg with hand-copied CSS rules: the labels use
  a NEW class, moonlab -- copy its rule from sky.css or the labels
  render at the 16px SVG default.
- Root cause of the above, and now also explained in the caption: a user
  spotted a gap at the top of the moon's arc near full moon and read it
  as a bug.  The panel plots midnight to midnight, but a lunar day runs
  about 50 minutes longer than a calendar day, so the moon's 24-hour
  track is an open curve -- the break sits wherever midnight catches the
  moon, and around full moon (moon transiting near midnight) that is
  right at the apex, above the plot floor where it shows.  The plot was
  correct all along: the moon genuinely does not cross those azimuths
  that day.  The 00/24 endpoint dots now make the break read as the day
  boundary it is.  (README and manual updated to match.)

## 1.10 2026/07/25
- FIX: on Skyfield 1.53 (the version Debian trixie packages) the almanac
  failed to start: "init: Could not find earth in ephermis file ...:
  'InMemorySpiceKernel' object has no attribute 'codes'.  The Skyfield
  almanac will not run."  Reports then fell through to the built-in
  PyEphem/weeutil almanac -- planets right, stars and Proxima gone, easy
  to misread as a star-catalog problem.  The in-memory ephemeris kernel
  (1.6, the SIGBUS guard) reproduced `SpiceKernel.__init__`'s assignments,
  and that set changes between Skyfield releases: 1.53's `__init__` also
  sets `codes` and `_vector_functions`, 1.54's sets neither.  The kernel now
  reuses `SpiceKernel.__init__` verbatim, swapping the SPK factory it
  consults for one that serves the already-read bytes, so it tracks any
  Skyfield release's initialization exactly (verified against 1.53 and
  1.54).  Skyfield 1.47 remains the minimum.
- The Sky page footer now tells the truth about what computed the page,
  instead of printing the full Skyfield/DE421/Hipparcos credit as static
  text no matter what.  The full credit appears only when the registered
  Skyfield almanac and its star catalog are actually live; when stars were
  requested but the catalog failed to load, the footer says "star catalog
  unavailable -- see the weewxd log"; with stars = false it says "star
  catalog disabled"; and when weewx-skyfield never registered at all (the
  page then renders off the built-in almanac's fall-through) it credits
  the built-in almanac and points at the log.  Field case: a user
  diagnosing missing stars quoted the old footer's Hipparcos credit as
  evidence the catalog had loaded -- it hadn't; the footer is now a
  place that failure shows.  (The ESA acknowledgment is required exactly
  when Hipparcos data is displayed, so it moves with the star credit.)
- Housekeeping: WXSKYFIELD_VERSION and SKIN_VERSION now match install.py
  again -- both had been left at 1.9 through the 1.9.1 release (install.py
  alone was bumped; it is one version scheme, not three).  A test now pins
  the three sites in lockstep.

## 1.9.1 2026/07/23
- Sample skin: the Sky page's card titles (`<p class="eyebrow">`) are now
  real `<h2>` headings, satisfying the current Nu Html Checker's rule that
  every `<section>` carry a heading (h1 -> h2 cards, no level skips).  The
  .eyebrow rule gains font-weight:400 so the headings keep the exact
  non-bold look; no visual change.

## 1.9 2026/07/18
- New eclipse tags, with no PyEphem counterpart:
  `next_/previous_lunar_eclipse` and `next_/previous_solar_eclipse`
  give the time of maximum
  of the nearest eclipse VISIBLE from the station (the eclipsed body above
  the horizon at maximum), each with a `_type` companion --
  penumbral/partial/total for lunar; for solar, the type as seen from the
  station (partial/annular/total), so inside the penumbra of a total
  eclipse the reported -- and observed -- type is partial.  Lunar
  eclipses come from Skyfield's eclipselib; solar eclipses are found
  natively, testing each new moon for a topocentric sun/moon disc
  overlap at the station.  The combined next_eclipse/previous_eclipse
  (with `_kind` and `_type` companions) picks the sooner (later) of the two
  kinds, so skins need no selection logic of their own.
- Every body, stars included, reports its constellation:
  $almanac.saturn.constellation ("Pisces") and .constellation_abbr
  ("Psc"), judged from the observer's topocentric place against the IAU
  boundaries (the boundary map ships inside the Skyfield library;
  nothing is downloaded).
- The Sky page: the countdown row gains the next eclipse visible from
  the station (lunar or solar, whichever is sooner, with its locally
  seen type and the year on its date), and each planet chip names the
  constellation the planet stands in.
- The README now explains why the bundled ephemeris is DE421 rather than
  the newer DE440s: the accuracy difference is invisible at almanac
  precision (refraction at the horizon dwarfs it), while DE440s would
  double the size of the release zip and the installed extension (new
  section, "Why the DE421 ephemeris (and not DE440)?").

## 1.8 2026/07/12
- weewx could fail to shut down if the SIGTERM landed during the Skyfield
  almanac's startup ephemeris/star-catalog load: weewxd stops by raising
  Terminate inside whatever the main thread is running, and `Sky.__init__`'s
  log-and-continue handlers swallowed it.  They now hand Terminate back.
- The Sky page's single-column layout (below 1160 px, e.g. phones and most
  iPads) no longer shrinks every section to its content width: the sky
  dome, timelines and table now fill the viewport as intended.  (The grid
  rule's align-items:start carried over into the flex-column fallback;
  the fallback now sets align-items:stretch.)

## 1.7 2026/07/11
- Three new panels on The Sky page, each embeddable in your own skin like
  the rest (README: "Using the Sky panels in your own skin"):
  * The Solar Year (daylength_svg) -- sunrise, sunset and solar noon for
    every week of the year over the civil/nautical/astronomical twilight
    bands, today marked in brass.  Local clock time, so the DST steps in
    spring and fall are real; polar day and polar night shade correctly.
    The costliest panel on the page (several hundred rise/set searches),
    but its samples anchor to fixed weekly instants, so the 1.4 result
    cache reuses them across report cycles -- the full price is paid once
    after startup, not every cycle.
  * The Lunar Month (lunation_svg) -- the current lunation, new moon to
    new moon, as thirty phase discs with the principal phases dated and
    today's disc ringed in brass.
  * The Sun's Path (sunpath_svg) -- today's altitude/azimuth arc with a
    dot every hour, the moon's path dashed beside it, twilight-depth
    bands below the horizon, on a fixed whole-compass azimuth axis so
    the arc's seasonal swing reads at a glance.
- The README now documents embedding the Sky panels in your own skin: a
  new section, "Using the Sky panels in your own skin", covers the
  skin.conf search-list registration, the sky.css classes the markup
  relies on, and every panel -- the three new ones included -- with its
  template snippet and a screenshot.  All screenshots moved from the
  repository root into screenshots/, and the Sky page's computation-cost
  note now reflects the result cache.

## 1.6 2026/07/08
- The engine now reads the DE421 ephemeris fully into memory instead of
  letting jplephem memory-map the file.  Rewriting the .bsp in place under
  a running weewxd -- exactly what "weectl extension install" over a live
  WeeWX does -- could kill the process with SIGBUS if a computation caught
  the sub-second copy window; the running engine is now immune to the file
  changing (or vanishing) underneath it.  Costs about 16 MB of resident
  memory.
- The Hipparcos star data license is now documented: ESA distributes the
  Hipparcos and Tycho Catalogues under CC BY-NC 3.0 IGO, and the README,
  wxskyfield_stars.dat and the Sky page footer now carry the required
  "Credit: ESA" acknowledgment.  The wxskyfield_stars.dat header also no
  longer calls itself celestial_stars.dat (a leftover from the celestial
  3.x extraction).

## 1.5 Release 2026/07/08
- Traditional astronomy colors on both chart plates.  The Sky page charts
  (and any skin embedding them) now draw the bodies the way star atlases
  do: yellow sun, silver moon, gray Mercury, pearly Venus, blue Earth.
  Mars, Jupiter, Saturn, Uranus, Neptune and Pluto were traditional
  already and are unchanged.  Two values bend tradition for legibility,
  the same compromise printed atlases make: Mercury keeps the gray FAMILY
  at two weights (dark on the light plate, light on night), and Neptune
  stays a readable mid-blue on night.  Pale bodies (sun, moon, venus) gain
  a thin per-body ring on the light plate -- on the dome and orrery dots,
  the ribbon bars (1px stroke) and the chip/table dots (inset box-shadow)
  -- so they hold their edge on paper; the night plate needs no rings and
  its markup stays as before apart from the new fills.
  This is a VISUAL change to default output: no API, tag, skin or
  configuration change, but pages will render with the new colors on the
  first report cycle after upgrading.  Skins attached to the old look can
  pass palette='classic-night' or palette='classic-light' -- the pre-1.5
  palettes, preserved verbatim.

## 1.4 Release 2026/07/08
- Result cache: expensive almanac computations are now cached at the
  computation layer, transparently (no configuration, no new tags).
  Day-window searches -- rise/set/transit, the effective-horizon body
  radius, and the `next_*`/`previous_*` events -- are reused across report
  cycles (a day's moonrise is computed once, not once per mention per
  page per cycle; a "next full moon" found once is served until it
  happens).  Instantaneous positions (alt/az, ra/dec, magnitudes, moon
  phase) are keyed on the exact timestamp: repeats within a cycle
  collapse, including desktop/smartphone twin pages and almanac_time
  loops anchored to fixed instants; a position at a new timestamp is
  always freshly computed.  Only raw floats are cached, never
  ValueHelpers, so skins with different formatters cannot leak into each
  other.  One deliberate tolerance: rise/set cache keys quantize the
  effective horizon to 0.002 degrees (refraction scaled by the almanac's
  live temperature/pressure drifts a few thousandths of a degree per
  cycle; without quantization nothing would ever be reused).  Worth well
  under a second of event time (worst measured 0.64 s over a 15-hour
  replay of real sensor data), below the refraction model's own
  uncertainty and small enough that displayed minutes agree with a fresh
  computation except when the true time sits within that fraction of a
  second of a minute boundary.
  Pools are bounded and cleared wholesale on overflow; correctness never
  depends on an entry being present.  The first cycle after a WeeWX
  restart or after local midnight runs at full uncached cost while the
  day's entries repopulate.  Measured on the eight-page
  paloaltoweather.com site (~3,200 tag evaluations per cycle, Raspberry
  Pi 5): template generation 17.7 s -> ~4.6 s per warm cycle.
- Sky page resilience: every $sky_page method (moon_svg, dome_svg,
  ribbons_svg, orrery_svg, analemma_svg, chips_html, table_html,
  countdown_html, header_sub, sun_is_up) now catches its own failures,
  logs the error, and renders that panel blank -- an unexpected error
  costs one panel, not the whole Sky page for that report cycle (defense
  in depth after the skyfield edge case guarded in 1.3).  Template-author
  errors are unaffected: an unknown palette name still raises the error
  listing the valid names.

## 1.3 Release 2026/07/06
- Harden rise/set/transit event conversion against a rare skyfield
  numerical edge: find_risings/find_settings can emit a wildly wrong event
  time (near Julian day zero -- "Python's datetime does not support
  negative years like the year -4713") when a body barely grazes the
  horizon.  Converting it crashed template generation for that report
  cycle (seen once in production).  Event times are now filtered to the
  search window before conversion (a time outside the window is by
  definition not that day's event), in the new stamps_within helper used
  by both find_rise_set and find_transit.  Regression test included.
- Housekeeping: SKIN_VERSION in skins/Skyfield/skin.conf now tracks the
  extension version (it had been left at 1.0 through 1.1 and 1.2; the skin
  files themselves were unchanged in those releases).

## 1.2 Release 2026/07/06
- Chart label placement fixes, prompted by the paloaltoweather.com celestial
  pages.  One backward-compatible API addition (dome_svg's label_scale,
  below); everything else is output markup only:
  * analemma_svg: month labels and the "today" label now sit radially outward
    from the figure's centroid, so they clear the curve at the lobes (Jun at
    the top, Dec/Jan at the bottom) and the axis labels; a month label that
    would land on the today label is skipped.
  * orrery_svg: body labels flip to the inside using an estimated text width
    (a fixed threshold clipped Saturn at the right rim), are clamped
    vertically, and de-overlap when neighbors share a rim (Saturn/Neptune
    near 0 degrees for years to come).  The 0-degree ray label is anchored
    inside the viewBox so it survives skins that enlarge .gridlab.
  * dome_svg: new optional label_scale argument grows every dome label
    (stars, bodies, cardinals, ring degrees) by that factor, with font sizes
    emitted inline so the collision layout matches the rendered size --
    useful for skins whose pages are scaled down (fixed-canvas smartphone
    layouts).  Default 1.0 keeps today's sizes.
  * dome_svg: labels are placed after all marks with collision handling --
    body labels (Sun/Moon/planets) nudge vertically until they clear each
    other; star labels are dropped on a collision (their dots keep the hover
    title).  The cardinal letters and the 30/60-degree ring labels are
    seeded into the collision layout, so body labels dodge them too.
    Planets bunched along the ecliptic no longer print over each other,
    and labels near the rim flip inward instead of clipping.

## 1.1 Release 2026/07/06
- Every $sky_page render method (moon_svg, dome_svg, ribbons_svg,
  orrery_svg, analemma_svg, chips_html, table_html, countdown_html,
  header_sub) takes an optional palette argument selecting the colors
  baked into its markup: 'night' (the default -- the shipped Sky page's
  plate) or 'light', a paper-atlas plate for light-themed skins, e.g.
  $sky_page.analemma_svg($almanac, palette='light').  The default output
  is byte-identical to 1.0; no skin.conf or CSS changes are needed.
  Typography is unaffected (it stays class-based, styled by the
  consuming skin's CSS).  An unknown palette name raises an error
  listing the valid names.

## 1.0 Release 2026/07/05
Initial release.  The almanac engine is extracted from weewx-celestial 3.0
(which embeds the same engine alongside its loop-packet fields); this
extension carries the report almanac alone.

- Replace WeeWX's built-in almanac (PyEphem or weeutil) for report
  generation.  Requires WeeWX 5.2 or later (the first release with
  extensible almanacs) and Skyfield 1.47 or later (the first release
  with find_risings/find_settings; on an older Skyfield the extension
  logs an error and leaves the built-in almanac in place).  Report tags
  such as $almanac.sunrise,
  $almanac.moon.transit, $almanac(horizon=-6).sun(use_center=1).rise and
  $almanac.next_full_moon are computed with Skyfield and JPL's DE421
  ephemeris, which is installed with the extension (no downloads at
  runtime).  PyEphem is not required.
- Everything WeeWX's built-in almanac computes is computed natively,
  including physical attributes ($almanac.venus.mag via Skyfield's
  Mallama/Hilton photometric models, phase, size/radius/radius_size,
  circumpolar/neverup, parallactic_angle), the moon's libration and
  selenographic colongitude (Meeus ch. 53), Jupiter's central meridian
  longitudes (IAU rotation elements) and Saturn's ring tilt (Meeus ch. 45).
  With PyEphem installed, anything this extension does not compute (e.g.,
  moon.subsolar_lat) falls through to the built-in almanac, as do almanac
  times outside the span of the bundled DE421 ephemeris (mid-1899 through
  2053); without PyEphem, all tags of the standard skins (and much more)
  work with Skyfield alone.
- The Sky page: a bundled one-page showcase skin (Skyfield), installed
  automatically and generated at `<HTML_ROOT>/skyfield/index.html` each
  report cycle.  A sky dome of the sun, moon (at true phase), planets and bright
  IAU-named stars above the station's horizon; rise/set ribbons over USNO
  twilight bands; an orrery of heliocentric longitudes; a weekly analemma;
  event countdowns; Jupiter CML, Saturn ring tilt and a full almanac
  table.  Self-contained HTML/inline SVG (no JavaScript libraries, web
  fonts or runtime downloads); location comes from weewx.conf.  Disable or
  retime it in [StdReport] [[SkyfieldReport]].
- Named star support (e.g., $almanac.rigel.rise, $almanac.sirius.mag), on
  by default (set stars = false in the Skyfield section of weewx.conf to
  turn it off).  Every official proper name of the IAU Catalog of Star
  Names (the Working Group on Star Names' IAU-CSN list) that has a
  Hipparcos number is supported, plus PyEphem's names as aliases -- 420
  names in all, covering 412 stars.  Star data comes from
  wxskyfield_stars.dat, an excerpt of the Hipparcos Catalogue (ESA SP-1200,
  1997; CDS VizieR I/239) installed with the extension.  Any other
  Hipparcos star can be addressed by catalog number ($almanac.hip_57939);
  install a full hip_main.dat in the user directory to serve all 118,218
  Hipparcos stars.  Unlike PyEphem, earth_distance and sun_distance work
  for stars with a measured parallax, in astronomical units.
- Where PyEphem and standard astronomical conventions differ, the almanac
  follows the standard definitions (see "Differences from PyEphem" in the
  README): custom horizons are geometric (no refraction), matching the
  USNO twilight definitions (an explicit horizon=0 cannot be
  distinguished from the default and gets the default
  refraction-and-radius treatment; use pressure=0 with use_center=1 for
  the geometric crossing of the true horizon); circumpolar/neverup use
  the same effective horizon as rise/set, so they always agree; rise/set honor the almanac's
  pressure/temperature (refraction is scaled from the standard 34
  arcminutes, and WeeWX's documented pressure=0 idiom turns it off);
  hlongitude/hlatitude are true heliocentric coordinates for every body
  including the moon, and for the sun they report Earth's heliocentric
  coordinates per the XEphem convention; $almanac.separation() takes
  (longitude, latitude) tuples and returns radians per the WeeWX 5.2
  almanac API, additionally accepts this almanac's own body binders
  ($almanac.separation($almanac.mars, $almanac.venus)), and calls made
  with PyEphem Body arguments are passed through to PyEphem when
  installed.
- The bundled files are prefixed `wxskyfield_` (wxskyfield_de421.bsp,
  wxskyfield_stars.dat) so that no other extension can claim them (and
  remove them on its uninstall).
- A malformed record in the star catalog disables only that star, not the
  entire catalog; a missing catalog degrades to per-tag errors, never a
  crash of report generation.
- A pytest test suite (tests/test_almanac.py), including permanent parity
  audits against the built-in almanac.  Run with:
  /path/to/weewx-venv/bin/python -m pytest tests
