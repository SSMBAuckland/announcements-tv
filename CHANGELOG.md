# Changelog

All notable changes to the SSMB Announcements TV display (`index.html`) are recorded here, newest first.

## 2026-12-09
- **Media clean-up:** removed 2 picture/video files of events more than 30 days past (5.3 MB): `videos/2026-11-08-diwali-fireworks.mp4`, `videos/2026-11-08-diwali-fireworks.webm`. The events stay; only their picture or video setting was taken off. The files are still in the git history.

## 2026-12-08
- **Media clean-up:** removed 1 picture/video file of events more than 30 days past (0.2 MB): `images/2026-11-07-kali-chaudash.jpg`. The events stay; only their picture or video setting was taken off. The files are still in the git history.

## 2026-12-07
- **Media clean-up:** removed 3 picture/video files of events more than 30 days past (1.2 MB): `images/2026-11-06-dhanteras.jpg`, `videos/2026-11-06-dhanteras.mp4`, `videos/2026-11-06-dhanteras.webm`. The events stay; only their picture or video setting was taken off. The files are still in the git history.

## 2026-12-02
- **From the admin team (WhatsApp) — Vachanamrut Jayanti:**
  - Added: 12 Dec Vachanamrut Jayanti Sabha (Evening Sabha; Vachanamrut Summary • Dandvats); 13 Dec Sukho Mevo Abhishek (Evening Sabha; Followed by Aarti). The festival entries on 13 Dec (Vinayaki Choth, Vachanamrut Jayanti) are unchanged.
- **Vachanamrut Jayanti** (Sat 12 – Sun 13 Dec), as the admin team asked on WhatsApp: a new `vachanamrut` theme after their poster, in deep maroon with gold times, saffron labels and cream text. The Today card's title becomes "Vachanamrut Jayanti" with "વચનામૃત જયંતી" under it (the Gujarati line only shows on screens with a Gujarati font, so it never comes out as empty boxes). The poster's picture of the Vachanamrut on its golden stand under a canopy is shown on both days (`images/2026-12-13-sukho-mevo-abhishek.jpg`; the first picture, for 12 Dec, didn't come through). The scenery: a marigold garland along the top, a faint lattice of gold line lotuses and large lotus mandalas over the field, a gold temple-arch frame round the Today card with a kalash at its peak, the Vachanamrut standing on its wooden stand under a canopy and draped with marigolds, very faintly behind the foot of the Upcoming panel, and brass diyas with flickering flames between pink lotuses along the bottom edge. Text sizes are unchanged.
- Beside a picture, the "Also today" column now gets as much room as the programme column, so a long name such as "Vachanamrut" fits at its 44px minimum instead of being cut off.

## 2026-12-01
- **Media clean-up:** removed 1 picture/video file of events more than 30 days past (0.1 MB): `images/2026-10-31-welcome-lalji-maharaj.jpg`. The events stay; only their picture or video setting was taken off. The files are still in the git history.

## 2026-11-30
- **"Starts in …" for the next event:** on a day with timed events, the next one to begin gets a soft highlight and a countdown under its time ("Starts in 25 min", "Starts in 2 hr 35 min") from 3 hours before it starts. It updates every minute and hands over to "On now" when the event begins. Uses the times already in the event list; nothing new to enter.

## 2026-11-29
- **From the admin team (WhatsApp) — Shibir 2027 – Swaminarayan Mahamantra:**
  - Added: 9 Apr Shibir 2027 – Day 1; 10 Apr Shibir 2027 – Day 2; 11 Apr Shibir 2027 – Day 3

## 2026-11-21
- **From the admin team (WhatsApp) — Tulsi Vivah Utsav:**
  - Added: 21 Nov Mandap Ropan; 21 Nov Thaal, Chesta & Aarti; 21 Nov Pithi and Seriko; 21 Nov Podhaniya & Prasad Bhojan; 22 Nov Fuliku; 22 Nov Aarti and Katha; 22 Nov Raas Utsav; 22 Nov Chesta & Podhaniya; 23 Nov Aarti; 23 Nov Lagna; 23 Nov Prasad Bhojan

## 2026-11-16 (Tulsi Vivah Utsav)
- **Tulsi Vivah Utsav** (Sat 21 – Mon 23 Nov), as the admin team asked on WhatsApp: a new `tulsivivah` theme in Tulsi green with marigold times and kumkum-pink labels. Its scenery shows a wedding mandap for Lalji Maharaj and Tulsibai: a maroon beam under the header with a fringe of marigold drops, a small kalash on top of each of its three banana-stem pillars, marigold strings wrapped round the pillars, and a chori (five stacked wedding pots) at the foot of each one. There is also a marigold and mango-leaf welcome toran along the top, a large faint Tulsi Kyaro with the Tulsi plant behind the foot of the Upcoming panel, a slow shower of marigold, rose and jasmine petals, and a marigold and red wedding frame round the Today card. All of it sits in the margins or very faintly behind the panels; text sizes and events are unchanged. The poster from 21 Nov wasn't in the repository, so the colours come from the occasion's motifs.
- New `FESTIVE_DAYS` list in `index.html`: gives a festival theme to a run of days, including days with no events (22 and 23 Nov). A `theme` named on an event (here "Tulsi Wedding Begins") now wins over a big festival's own theme on the same day (Prabodhini Ekadashi on 21 Nov).

## 2026-11-16
- **Daily health check** (6:30 am NZ, `.github/workflows/daily-health-check.yml`): checks the live website is up and showing the latest version, that today and the next two days display without errors with their pictures and videos, and that the last TV screen refresh worked; warns when the event list is about to run out. Problems open a GitHub issue ("TV display health check failed") and email the admins; it closes itself on the next good check. `scripts/check_display.py` can now check the live site (`--url`).
- **Old media clean-up** (same run, `scripts/cleanup_media.py`): pictures and videos of events more than 30 days past are removed, keeping the site small and quick for the TVs. The events stay; files remain in the git history.

## 2026-11-07
- **Kali Chaudash** (Sat 7 Nov): the "Also today — Hanuman Pujan" column is removed (the calendar entry is marked `"hidden": true`), so it no longer covers the Hanumanji picture. The programme, picture and festival message are unchanged.

## 2026-11-06
- **From the admin team (WhatsApp) — Diwali & Annakut Utsav:**
  - Updated: 7 Nov Kali Chaudash; 8 Nov Lakshmi Poojan; 8 Nov Deepotsav Aarti

## 2026-11-04 (later)
- **Days with no events:** the shlok is now shown whole instead of in parts, in large type (40–72px). 193 of the 195 shloks fit whole; only the two very long combined ones (Shloks 3–6 and 49–54) are still shown in parts, so their text stays readable from across the hall. Days with events keep the shlok band at the foot, in parts as before.

## 2026-11-04
- **Days with no events:** the Shikshapatri shlok now fills the middle of the Today card in large type (up to 72px), and "Enjoy a blessed day of satsang and seva." moves to the band at the foot of the card where the shlok used to be (swapped as the admins asked, from a photo of the TV). Days with events are unchanged.

## 2026-10-28 (Diwali background video)
- **Background videos:** an event can now set a full-screen background video for its day (`backgroundVideo`, files in `videos/`). It loops silently behind everything, replaces the day's coloured background and the scenery along the bottom and behind the panels, and keeps the garland along the top. A dark tint over it and more solid panels keep the text as readable as on any other day. If the video can't play, the day's normal look stays. The display check reports a background video that won't play.
- **Diwali** (Sun 8 Nov): the golden fireworks video the admins sent is the background, with the marigold garland on top; the red Diwali background, the row of diyas along the bottom and the faint rangoli are removed for the day. Shrunk from 17 MB to about 2.6 MB (1280×720, 24 fps, no sound) so the TV players load and loop it smoothly.
- `scripts/prepare_video.py` takes `--max-side` (e.g. 1280 for a full-screen background).

## 2026-10-28 (videos)
- **Videos with an event:** an event can now have a short animation (`video`, files in `videos/`) where a picture would go. It plays silently on a loop, fading into the card like a picture, with the event's picture shown until it starts and in its place if it can't play. The display check reports a video that won't play.
- **Dhanteras** (Fri 6 Nov): the animated "Happy Dhanteras" greeting the admin team sent (the pot of coins and diyas, shimmering), cropped and shrunk to under half a megabyte, as the admins asked.
- **Lalji Maharaj's Visit** (Sat 31 Oct): renamed "Welcome, Lalji Maharaj" as the admins asked, with his picture zoomed out to show his folded hands too; it now sits above the event text.

## 2026-10-28
- **From the admin team (WhatsApp) — Kali Chaudash background picture:**
  - Updated: 7 Nov Kali Chaudash

## 2026-10-28
- **From the admin team (WhatsApp) — Dhanteras background picture:**
  - Updated: 6 Nov Dhanteras

## 2026-10-28
- **From the admin team (WhatsApp) — Dhanteras background picture:**
  - Updated: 6 Nov Dhanteras

## 2026-10-27
- **From the admin team (WhatsApp) — Lalji Maharaj's Visit look** (Sat 31 Oct 2026): removed the row of white lotuses along the bottom edge and the two faint flower rangolis in the background. The welcome toran, sky wash, falling petals, card frame, picture, colours and all text are unchanged.

## 2026-10-26
- **From the admin team (WhatsApp) — Lalji Maharaj's Visit:**
  - Updated: 31 Oct Lalji Maharaj's Visit (time is now "5:00 PM onwards"; the welcome toran, lotus and flower theme, picture and poster colours stay as they were)

## 2026-10-26 (Lalji Maharaj's Visit, poster look)
- **From the admin team (WhatsApp) — Lalji Maharaj's Visit festive look in the poster's colours** (Sat 31 Oct 2026 only): the saffron-and-gold look is replaced by a light, airy one after the official poster (light blue and white, maroon title): a welcome toran of white and light blue flowers with maroon beads along the top, white lotuses along the bottom, a soft light-blue sky wash with faint flower rangolis and a slow shower of petals behind the panels, a light blue and maroon double frame around the Today card, flowers either side of the "Mandir Programme" label and a sky-blue glow behind the event name. The panels stay dark with light text (a light background would have made the text harder to read from across the hall); Lalji Maharaj's picture, all wording and text sizes are unchanged.

## 2026-10-26 (pictures)
- **Pictures with an event:** an event can now show a picture in the Today card (`image`, a file in `images/`). Upright pictures (murtis, posters, portraits) stand on the right and fade into the card towards the text; wide ones fill the top of the card and fade to dark behind the text under them. The text keeps its sizes; the shlok gives way on picture days, and a picture that can't be loaded is left out (the display check reports it).
- **Colours from a poster:** an event's `palette` sets the day's colours (field, accent and label hues), so the screen can match the poster the admins shared. The field stays dark and the text light; a festival theme keeps its scenery.
- **Lalji Maharaj's Visit** (Sat 31 Oct): Lalji Maharaj's picture from the poster the admins sent (cropped to him, without the poster's text and logos) beside the event, and the poster's blue and maroon as the day's colours.
- Removed the purple placeholder photo layer (`background.svg`) added earlier today: it darkened every day, and pictures now go with their event instead.

## 2026-10-26 (photo background)
- **From the admin team (WhatsApp) — photo background:** the display now has a photo layer behind everything, with a dark gradient over it so event names, dates and times stay high-contrast. The picture was not available to us, so a plain purple placeholder (`background.svg`) is in place; add the real picture next to `index.html` and point the `.screen::after` url at it. Text and sizes are unchanged; no events added.

## 2026-10-26 (later)
- **From the admin team (WhatsApp) — Lalji Maharaj's Visit festive look** (Sat 31 Oct 2026 only): the day gets its own warm saffron-and-gold theme (`"theme": "lalji"`), a marigold toran along the top with faint rangolis behind, a gold double frame around the Today card, gold stars either side of the "Mandir Programme" label and a warm glow behind the event name. All text and sizes are unchanged.

## 2026-10-26
- **From the admin team (WhatsApp) — Lalji Maharaj's Visit:**
  - Added: 31 Oct Lalji Maharaj's Visit

## 2026-10-21 (later)
- **Sharad Poonam festive look** (Sun 25 Oct 2026, and 14 Oct 2027): the Today title becomes **"Happy Sharad Poonam!"**, and the moonlit blue theme gets its own scenery, drawn in code and kept faint behind the text: a white jasmine garland with pearl drops along the top, a large glowing full moon with twinkling stars, and crossed raas dandiyas over the Yamuna's ripples along the bottom.

## 2026-10-21
- **From the admin team (WhatsApp) — Sharad Purnima Raas:**
  - Added: 25 Oct Thaal and Chesta; 25 Oct Aarti and Nitya Niyam; 25 Oct Sharad Purnima Raas; 25 Oct Podhaniya; 25 Oct Prasad Rupi Bhojan

## 2026-10-21
- **From the admin team (WhatsApp) — Removed: Hello Haiku 1008:**
  - Removed: 20 Oct Hello Haiku 1008

## 2026-10-21
- **From the admin team (WhatsApp) — Hello Haiku 1008:**
  - Added: 20 Oct Hello Haiku 1008

## 2026-10-21
- **Groundwork for updates from WhatsApp** (not switched on yet). A new GitHub Action, *WhatsApp update*, will put announcements the admin team approves on WhatsApp onto the display. Plain event changes go through `scripts/apply_update.py` (no AI); festive themes and other changes are made by Claude Code. Every change is checked at 1920×1080 by `scripts/check_display.py` before it is published. No change to what the screen shows.

## 2026-10-20 (later)
- **Sat 7 Nov:** the programme item is renamed from "Hanuman Jayanti" to **Kali Chaudash** (6:45 PM onwards; Hanumanji Jeevan Akhyan; Pujan, Aarti & Chalisa Paath). The calendar's own "Kali Chaudash" entry is hidden that day so it isn't listed twice, and its festival message moves to the programme item. Kali Chaudash keeps the saffron Hanuman theme and scenery (also in 2027, where the calendar spells it "Kali Chaudas").

## 2026-10-20
- **Hanuman Jayanti, Diwali and Annakut programmes** added as "Mandir Programme" items:
  - **Sat 7 Nov:** Hanuman Jayanti, 6:45 PM onwards (Hanumanji Jeevan Akhyan; Pujan, Aarti & Chalisa Paath).
  - **Sun 8 Nov:** Lakshmi Poojan 6:00 – 7:00 PM, Thaal and Chesta 7:00 PM, Aarti, Nitya Niyam and Katha 7:30 PM, Deepotsav Aarti 8:00 PM. The calendar's "Laxmi Pujan" is hidden that day (marked `"hidden": true`, so the weekly sync won't add it back).
  - **Mon 9 Nov:** Annakut Aarti and Thaal 4:00 – 4:30 PM, Annakut Darshan 4:00 – 7:00 PM, Thaal, Chesta, Katha & Ashirwad Clips 6:30 – 7:30 PM, Aarti and Nitya Niyam 7:30 PM, Sneh Milan 7:45 PM (followed by Mahaprashad).
- **Festival scenery**, drawn in code (works offline, faint enough not to compete with text): Hanuman Jayanti — saffron theme, saffron flags across the top and faint mountains along the bottom; Diwali — marigold garland, a row of flickering diyas and a faint rangoli; Annakut — marigold garland, the Govardhan hill and rows of laddoo offerings. Hanuman Jayanti is a new themed festival (no countdown, so Diwali's countdown isn't displaced).
- The Shikshapatri shlok is hidden on these three days (`"hideShlok": true` on an event hides it for that day) so the programme gets the room.
- A programme of four or more items now uses the full width of the Today panel, with the day's festivals on one "Also today" line above it. "On now" sits beside the event name in timetable rows.

## 2026-10-19
- **Calendar sync:** added 1 new event from the Bhuj Mandir calendar:
  - 5 Nov 2026 Vaghbaras

## 2026-10-19
- **Weekly calendar sync.** A GitHub Action now checks the Bhuj Mandir Google Calendar every Monday at 6 am (NZ) and adds any new events, using the same filtering as the 2027 import. It only adds events (never edits or removes them), writes a changelog entry for what it added, and refreshes the website and TVs. It can also be run by hand from the Actions tab. Script: `scripts/sync_calendar.py`; workflow: `.github/workflows/calendar-sync.yml`.
- The Yodeck refresh workflow can now also be called by other workflows (needed because automatic commits don't trigger it).

## 2026-10-18
- **2027 events added** from the Bhuj Mandir "Australia and New Zealand Utsav" Google Calendar (278 entries, 3 Jan – 29 Dec 2027). Festival messages are reused where the same festival already had one (123 entries).
  - Left out, as with the 2026 list from the same calendar: daily/monthly observances (Pradosh Vrat, Masik Shivratri, Amas, Vrat ni Poonam), instructions for the pujaris ("Swing Shree Thakorji in the paranu…", "adorn Shree Thakorji in…"), astronomical notes ("Sun enters…", "Holashtak … at"), Snan/Kamurta notices and the individual daily Shraddh days (Shraddh Begins, Mahalay Ends and Sarvapitri Shraddh are kept).
  - Historical anniversaries ("Birth of Sadguru Brahmanand Swami", "Shree Hari gave diksha…") are included, with the Samvat year and place as a note, and are listed after the day's festivals.
  - "… Fast" is dropped from names (e.g. "Safala Ekadashi", "Shree Ramnavmi").
- New big festivals with their own colour theme and countdown: **Shree Swaminarayan Jayanti** and **Janmashtami**. Annkutotsav and Nutan Varsh are also recognised under the 2027 calendar's spellings ("Annakutotsav", "New Year begins").
- Very full days: if a day still doesn't fit at wall-legible sizes, the lowest-priority items are replaced by a "+ N more today" line (or "+ N more" in Upcoming) instead of being cut off.
- Long festival names in the countdown strip (e.g. "Prabodhini Ekadashi") shrink to fit.

## 2026-10-14
- Fixed misaligned layout when the Mandal programme has only one item beside festivals (e.g. 14 Oct "Special Sabha: Seva" with Vinayaki Choth): it was drawn as a one-row timetable, squeezing the name into three lines with the time out of line. A single item now stacks — heading, large name, time — all on one left edge. Timetable rows are used only when there are two or more timed items.

## 2026-10-13
- **Readable from across the hall.** On the TV, text never shrinks below wall-legible minimums: event names 56px (44px for festivals in the side column), today's times 40px, Upcoming names 38–42px and times 30–32px, notes / festival message / "Earlier today" / shlok 28–30px, small capital labels 22–24px (previously some text went as small as 13px). Phones keep their own sizing.
- When a day is too full to fit at those sizes, the least important content gives way instead of text shrinking: the festival message and introductions on the Today panel, notes and source labels in Upcoming.
- **Calmer, clearer layout:**
  - Smaller clock (196 → 140px) and slimmer header, so the events get the space. The date is plain text on the right (it still opens the preview calendar when clicked).
  - Pills removed: "Mandal Santos Schedule", "Tomorrow", "Also today" and the seconds are now small gold capitals or plain text; no more card inside a card on busy days (a hairline divides the programme and festival columns).
  - Any day with two or more timed events shows a timetable (time | event) with the times lined up in one column; "onwards" sits beneath its time. A single event stays large and centred.
  - The event in progress gets a soft highlight across its row, with a glowing dot and "ON NOW" under the time.
  - "Today at the Mandir" and "Upcoming Events" titles have a fine gold rule instead of an underline.
  - The festival countdown is a compact strip: "8 days to go │ Countdown to Dashera".
- Bigger header and Upcoming text (weekday 54px, date 38px, Upcoming names up to 62px).
- Long shloks are split into shorter parts (about 180 characters at most) so every part fits the band at the larger size.

## 2026-10-10
- **Bigger events on busy days.** When today has both Mandal Santos Schedule items and festivals, the Today panel now splits in two:
  - **Left (two-thirds):** the Mandal programme in its own highlighted card, laid out as a timetable (time on the left, event on the right) under a gold "Mandal Santos Schedule" heading. "Earlier today" sits at the bottom of this card.
  - **Right (one-third):** festivals under an "Also today" label, with the festival message. Festival names are never more than 80% of the programme's size, so the programme always leads.
- On busy days (two columns, or three or more events still to come) the Shikshapatri band is slimmer (164px instead of 236px, text up to 30px instead of 40px), giving the events more room. Quiet days keep the larger shlok.
- Slightly larger maximum sizes for days with 2–5 events.
- Event sizing now also checks width, so a long word such as "Bhojan/Ahar" shrinks to fit instead of running off the edge.

## 2026-10-09
- Added "Q&A with Santos, 7:00 PM onwards" to Saturday 10 Oct.
- **Live event status on the Today panel:** the event in progress gets an "On now" tag beside its time, and finished events move out of the main list into a small "✓ Earlier today" line underneath, so the next event is always the big one. When everything with a time has finished, the panel says "Today's programme is complete – Thank you for joining us". Events without a time (festivals) are never marked finished. An event with only a start time is treated as running until the next timed event (at most 3 hours, or 90 minutes if it's the last one); "onwards" runs to the end of the day.
- Previews can now set a time of day too: `?previewDate=2026-10-10&previewTime=19:30`.
- Saturday 10 Oct programme: Mahapooja (3:30 AM), Anushthan (6:00 AM, as per the schedule) and Aarti, Nitya Niyam & Katha (7:00 AM). Replaces the earlier "Anushthan & Q&A with Santos, 7:45 – 9:00 AM" entry.
- The "Mandal Santos Schedule" label (and any other source label) now appears once above a run of events that share it, instead of on every line.
- The festival countdown card now hides itself when tomorrow's events would otherwise be squeezed too small to read (or cut off).

## 2026-10-08
- Added the full 9 Oct evening programme: Thaal, Chesta, Aarti & Nitya Niyam (6:15 – 7:00 PM), Mahaprashad (7:00 – 8:00 PM) and Katha Parayan – Day 5 (8:00 – 9:30 PM). Fixed the old note that put Mahaprashad after the Katha.
- Added subtle ambient animations: the background glow slowly drifts, a few soft sparks in the day's accent colour float upwards, a gentle halo breathes behind the crest, and a band of light passes across the festival countdown card every few seconds. Only transform/opacity are animated so the Yodeck player stays smooth, and all of it switches off for viewers who ask their device for reduced motion.
- Fixed missing spaces in shlok 206 ("Dharma (virtue), Artha (wealth), Kama (pleasure) and Moksha (salvation)"), which was being cut off on phones.

## 2026-10-05

### Added
- **Festival messages:** on festival days, the festival's short message now appears in italics under today's events (one per day, the main festival's own message first).
- **More upcoming days:** the Upcoming panel now shows up to 4 upcoming days (the next one in full, the rest as compact rows) when they fit, and the title changes to "Upcoming Events".
- **Festival countdown:** for the 21 days before Navratri, Dashera, Sharad Poonam, Diwali, Annkutotsav, Nutan Varsh and Prabodhini Ekadashi, a "Countdown to …" card appears at the bottom of the Upcoming panel. It is hidden when the festival is already listed in the panel.
- **Festival themes:** each of those festivals gets its own colour theme on the day. Navratri, Dashera, Diwali and Nutan Varsh also replace the "Today at the Mandir" title with a greeting (e.g. "Happy Diwali!", "Nutan Varshabhinandan!"). The festival list is `FESTIVALS` in `index.html`.

- **Festivals listed first:** within each day, big festivals come first (e.g. Diwali before Laxmi Pujan and Chopda Pujan), then other festivals, then scheduled programmes such as the Mandal Santos Schedule.

### Fixed
- Removed the duplicate "Chopada Poojan" (8 Nov, same as Chopda Pujan) and the second "Gita Jayanti" (20 Dec).
- Removed a double space in "HH 1008 Acharya Shree Koshalendra Prasadji Maharaj".
- Shloks that share one translation (3–6, 49–54, 77–78, 81–82, 93–95, 101–102, 109–110, 153–154, 175–176, 194–195) are now shown once, labelled e.g. "Shikshapatri, Shloks 3–6" (212 entries → 195).
- Fixed broken words in shlok text ("rosaries", "non-violence", "households", "marriage-connections", "sensory-organs") and removed the "(Vide page 5 SHIKSHAPATRI ARTHA DEEPIKA)" note from shlok 1.

## 2026-10-04

### Changed
- Rebuilt the dashboard layout and rendering script (file size cut from ~394 KB to ~236 KB).
- Fonts (Philosopher and others) are now embedded directly in the page instead of loaded from Google Fonts, so the screen no longer needs an external network request to show the correct typography.
- Header now shows the Mandir crest with the name "Shree Swaminarayan Mandir Bhuj — Auckland, New Zealand", alongside the clock (with seconds) and date card.
- "Today at the Mandir" panel and "Upcoming Event" panel reworked, with new automatic layout fitting for long notes and portrait screens.
- Rotating shlok band now paginates long shloks and shows its source.
- Daily colour theme generation rewritten.
- Page language set to `en-NZ`.

### Events
- **4 Oct 2026:** the separate "Mahapooja" (6:00 AM) and "Pothi Yatra & Raas" (5:15 PM onwards) entries are merged into a single "Mahapooja & Raas" entry, 7:45 – 9:00 AM, "Followed by Pothi Yatra & Raas".
- **9 Sep 2026 (Bal Krishna Chhathi):** added an introduction message.

## 2026-10-03
- Updated Mahapooja and Raas details.

## 2026-09-29
- Reverted the display to the previous Claude-generated version.
