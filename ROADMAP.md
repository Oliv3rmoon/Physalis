# Physalis — Release Pace & Roadmap

[← Back to README](README.md) · [Open issues](https://github.com/Oliv3rmoon/Physalis/issues) · [Changelog](docs/CHANGELOG.md)

<p align="center">
  <img src="docs/images/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

## Official Release Pace (Project Quicksilver & Steady-State Cadence)

Physalis (`PPSA99003`) launches as **Wave 2: Media & Streaming** of the 4-wave **Project Quicksilver** rollout, then runs on the **Monthly Media** lane (**Week 4** of the 4-week rotating drop calendar):

| Wave / Cycle | Apps Shipping | Status / Focus |
| :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0**, **Physalis 2.0: Lantern** *(this repo)*, **Petunia 1.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne**, **Mandrake 2.0: Sovereign** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |
| **Ongoing — Week 4 (Monthly)** | **Dulcamara** *(minor)* + **Physalis** + **Petunia** | Monthly IPTV, Plex, playback resilience & UI drop |

- **24–48h Emergency Hotfixes:** Out-of-band anytime for crashes, Rest Mode failures, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access (3–5 days early):** Verified `nightly` Discord Insiders receive builds at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** alongside complete GPL-3.0 Corresponding Source.
- **Public Distribution:** Physalis `v2.0.0`+ ships publicly **1-click inside Solanum** via `https://nightly-store.nightly-ps5.workers.dev` (SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 source at `/v1/source/physalis/<tag>/`).

---

## Feature Ideas (Inherited from ProsperoTV)

Ideas for future versions: some asked for by the community, some our own.
None of them is scheduled or promised, and the order inside a group means
nothing. What the app already does is listed under
[Features](docs/GUIDE.md#features).

To ask for something that is not here, or to say which of these matters to
you, [open an issue on Physalis](https://github.com/Oliv3rmoon/Physalis/issues) (or upstream [ProsperoTV](https://github.com/ThatGuyKalvin/ProsperoTV/issues)).

## From recent reports

- [ ] **Surround sound to a receiver.** Sending 5.1 sound as it is, instead
  of mixing it down to stereo, when the console's output allows it.
  [Decoded PCM support is implemented and console-tested](docs/SURROUND_AUDIO.md);
  physical receiver/speaker verification remains pending.
- [ ] **Crash reports.** When the app closes by itself, the next launch
  offers to save what happened, to send with a report.
- [ ] **Choosing the quality.** Picking a lower quality of a channel by hand,
  or automatically when the connection cannot keep up.
- [ ] **Checking a source.** Going through a source's channels in the
  background and marking the ones that do not open, instead of finding out
  one at a time.

## Watching

- [ ] **Recording.** Saving what is playing to a USB drive, and scheduling a
  recording from the programme guide.
- [ ] **Continue watching.** Resuming a movie or an episode where it was
  left, and playing the next episode when one ends.
- [ ] **Moving within a film.** Skipping by ten seconds or a minute, a bar
  with the time elapsed, and chapters where the file has them.
- [ ] **Playback speed.** Faster or slower, for films and catch-up.
- [ ] **Picture controls.** Zoom and fill for 4:3 and letterboxed channels,
  and the size and colour of subtitles.
- [ ] **Picture in picture.** Keeping a channel in a corner while browsing
  the guide or the lists.
- [ ] **Sound delay.** Moving the sound earlier or later on a channel whose
  own timing is wrong.
- [ ] **Reminders.** Marking a programme in the guide and being told when it
  starts.

## Browsing

- [ ] **Channel numbers.** The provider's numbering, and a number pad to
  jump to a channel.
- [ ] **Arranging channels.** Reordering and renaming channels and
  favorites, and hiding a single channel rather than a whole category.
- [ ] **One search for everything.** Live channels, movies, TV shows and the
  guide from the same box.
- [ ] **Movie and show details.** Poster, plot, cast, year and rating from
  the provider, with sorting and filters by genre or year.
- [ ] **Recently added and most watched.** Two more lists beside Favorites
  and Recent.
- [ ] **A home screen.** What was being watched, the favorites, and what is
  on now on the usual channels, in one place.

## Sources

- [ ] **Playlists from a USB drive.** Loading a playlist from a file, not
  only from an address.
- [ ] **Request settings for a source.** Its user agent, referrer and other
  headers, editable in the app.
- [ ] **A guide of your own.** Adding an XMLTV address and matching it to a
  playlist's channels.
- [ ] **Account information.** The expiry date and connection limit of an
  Xtream account, with a notice before it runs out.

## Household and the phone

- [ ] **More on the phone remote.** The channel list and the guide on the
  phone, playing a channel with a tap, and typing a search there.
- [ ] **Viewing limits.** A daily allowance or a bedtime in the kids' mode.
- [ ] **Sharing between consoles.** Favorites and sources carried over the
  home network, without a USB drive.
- [ ] **More languages.** More interface languages, and right-to-left
  layout for Arabic and Hebrew.

## The app

- [ ] **Themes.** A choice of looks for the interface.
- [ ] **A screensaver.** While paused or idle in the menu, to protect OLED
  screens.
- [ ] **Accessibility.** Larger text, high contrast, and spoken focus if the
  console's text-to-speech can be used.
