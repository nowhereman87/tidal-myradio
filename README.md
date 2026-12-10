# My Radio for Tidal
Portable daily personalized radio-like playlist generator for TIDAL. Linux and Windows lightweight script that builds and updates up to four distinct playlists directly in your TIDAL account combining your saved albums, playlists, favorite tracks, rediscovered deep cuts, smart curation rules, and optional Last.fm history reinforcement.

Disclaimer: This project was conceived, guided, and tested by me, with code, scripts, and documentation written by AI (Gemini). All curation logic, configuration choices, and real-world runs were reviewed and validated in practice to ensure reliability and transparency.

---

## Table of Contents

1. [Overview & How It Works](#overview--how-it-works)
2. [Default Radio Profiles & Differences](#default-radio-profiles--differences)
3. [Curation, Deduplication & Quality Filters](#curation-deduplication--quality-filters)
4. [Configuration Reference (`config.toml`)](#configuration-reference-configtoml)
5. [Last.fm Integration (4 Modes & Fallback Chain)](#lastfm-integration-4-modes--fallback-chain)
6. [Quick guide, how to run, CLI Flags & Automatic Scheduling](#quick-guide-how-to-run-cli-flags--automatic-scheduling)
7. [Security, Privacy & Transparency](#security-privacy--transparency)
8. [Credits, Ecosystem & License](#credits-ecosystem--license)

---

## Overview & How It Works

Each run follows a clear pipeline:

1. **Authentication & Session Reuse:** Connects to TIDAL via OAuth and stores session tokens locally in `tidal_session.json` so subsequent runs do not require manual login.
2. **Cooldown & Schedule Guard:** Checks `last_run.json` against `min_hours_between_runs` unless `--force` is passed.
3. **Taste & History Loading:** Reads your saved TIDAL albums, playlists (including optional owned playlists), favorite tracks, and favorite artists, enriched with optional Last.fm data and a rolling history (`radio_history.json`) to avoid recent repeats.
4. **Keyword & Tag Detection:** Extracts up to 10 automatic taste keywords (`detected_tags`) from your library/history and blends them with your custom `user_tags`.
5. **Candidate Pool & Discovery:** Builds candidate tracks from your library, forgotten favorites, recent top tracks, expanded artist/24-month track radios, and filtered external recommendations.
6. **Playlist Assembly & Sync:** Enforces per-radio quotas, cross-radio overlap caps, consecutive-artist spacing, and audio/edition preferences before updating the target playlists and descriptions in TIDAL (or printing a full preview under `--dry-run`).

---

## Default Radio Profiles & Differences

By default, four radio profiles are defined under `[radios.*]`, each tuned for a different balance of familiarity, discovery, length, and audio quality:

| Profile | Default Playlist Name | Target Tracks | Taste vs. Discovery (`1–10`) | External Share (`%`) | Expanded Radio (`1–10`) | User Tags Weight | Special Behavior |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `my_radio` | `My Radio` | `100` | `3` (familiar + light exploration) | `20%` | `3` | `0.70` | Core daily mix anchored in recent albums, playlists, and top favorites. |
| `my_radio_mix` | `My Radio Mix` | `200` | `5` (balanced mix) | `30%` | `5` | `0.40` | Broader blend of library, forgotten favorites, and fresh radio picks. |
| `my_radio_plus` | `My Radio +` | `300` | `8` (adventurous discovery) | `45%` | `7` | `0.20` | Extended discovery pushing deeper into similar artists and new sounds. |
| `my_radio_hifi` | `My Radio Hi-Fi` | `100` | `6` (curated exploration) | `20%` | `3` | `0.70` | Enforces lossless/Hi-Res (`require_max_hires = true`) and prioritizes remasters, deluxe, and audiophile editions (`prefer_hires_remaster_master = true`). |

---

## Curation, Deduplication & Quality Filters

* **No Back-to-Back Same Artist (`prevent_consecutive_artist`):** Reorders/selects tracks so the primary artist does not appear consecutively when alternatives exist.
* **Rolling History & Alternate Versions (`radio_history.json`):** Tracks recently used songs to prevent monotonous repeats across runs while allowing distinct versions (such as live, acoustic, or deluxe editions) when appropriate.
* **Cross-Radio Overlap Cap (`max_cross_radio_overlap_ratio`):** Limits how much tracks can repeat across different playlists generated in the same run so each radio keeps its own identity.
* **Quality & Noise Filtering (`[quality_filters]`):** Filters low-effort AI/spam/karaoke/tribute tracks when `filter_ai_and_spam = true`, respects `min_suggested_duration_sec`, protects niche/underground artists when `protect_underground_artists = true`, and excludes artists or keywords listed in `blocked_artists` and `blocked_keywords`.

---

## Configuration Reference (`config.toml`)

On first run, `config.toml` is generated from `config.example.toml`.

### Top-Level Switches
* `use_owned_playlists` (`true` | `false`, default `true`): Includes playlists created by you in TIDAL as taste input (saved/liked third-party playlists are already used).
* `include_generated_radios` (`true` | `false`, default `false`): Keeps generated radio playlists out of future input pools by default to prevent feedback loops.

### `[general]`
* `target_tracks` (`20..500`, default `100`): Default track count when a radio profile omits `target_tracks`.
* `dry_run` (`true` | `false`, default `false`): Simulates runs in the console without modifying TIDAL playlists.
* `prevent_consecutive_artist` (`true` | `false`, default `true`): Avoids consecutive tracks by the same main artist.
* `min_hours_between_runs` (`0..720`, default `6` or `12`): Minimum cooldown hours between normal runs (`0` disables cooldown).
* `schedule_interval_hours` (`1..168`, default `24`): Desired scheduler interval in hours (`24` = daily, `< 24` = every N hours).
* `schedule_daily_at` (`"HH:MM"`, default `"06:00"`): Daily start time when `schedule_interval_hours >= 24`.
* `max_cross_radio_overlap_ratio` (`0.0..0.30`, default `0.10`): Maximum fraction of tracks shared across different radios in a single run.

### `[radios.<name>]`
* `enabled` (`true` | `false`): Enables or disables the radio profile.
* `playlist_name` (string): Destination playlist title in TIDAL.
* `target_tracks` (`20..500`): Desired number of tracks in that playlist.
* `taste_discovery_factor` (`1..10`): `1–2` stays very close to core habits; `3–4` leans familiar; `5–6` balances both; `7–8` favors discovery; `9–10` maximizes deep/rare exploration.
* `suggested_tracks_percent` (`0..80`): Target share of external discovery tracks.
* `expanded_radio_level` (`1..10`, capped up to 70% of radio quota): Controls influence from artist radios, recent track radios, and related history picks.
* `user_tags` (comma-separated string, up to 10 tags): Custom keywords/editions/genres to steer the radio (e.g., `"mfsl, edition, audiophile, acoustic"`).
* `user_tags_influence` (`0.0..1.0`): Weight given to `user_tags` in that radio.
* `detected_tags` (comma-separated string, up to 10 tags): Auto-detected keywords from your library/history.
* `require_max_hires` (`true` | `false`): Requires lossless/Hi-Res quality when available.
* `prefer_hires_remaster_master` (`true` | `false`): Prioritizes remastered, deluxe, and audiophile releases over standard/compilation editions.

### `[tidal_library]` & `[history_and_favorites]`
* `[tidal_library]`: `recent_albums_count`, `tracks_per_recent_album_range`, `recent_playlists_count`, `recent_playlists_percent_range`, `random_older_album_tracks_range`, `random_older_playlist_tracks_range`, `rediscover_unplayed_library`.
* `[history_and_favorites]`: `recent_window_days`, `forgotten_favorites_percent_range`, `recent_top_tracks_range`.

### `[quality_filters]`
* `protect_underground_artists` (`true` | `false`): Prevents filtering out smaller or niche artists.
* `artist_identity_strictness` (`"flexible"` | `"strict"`): Controls artist name matching on external suggestions.
* `filter_ai_and_spam` (`true` | `false`): Filters low-effort AI, spam, or novelty noise in external picks.
* `min_suggested_duration_sec` (`0..600`): Minimum duration in seconds for external picks (`0` = disabled).
* `blocked_artists` (list of strings/IDs): Artists excluded completely (including features).
* `blocked_keywords` (list of strings): Case-insensitive keywords blocked in external picks.

---

## Last.fm Integration (4 Modes & Fallback Chain)

Configure Last.fm under `[lastfm]` (`enabled = true` or `false`). Last.fm acts as a **reinforcement layer**—boosting known artists, helping surface forgotten library tracks, and seeding related suggestions—without replacing your TIDAL library.

1. **API Mode (`mode = "api"`):**
   * Uses `username` and `api_key` (or the `LASTFM_API_KEY` environment variable) to query Last.fm listening history and top artists/tracks.
   * Ideal when the Last.fm API is reachable and you want live scrobble/chart data.
2. **CSV Scrobble Export Mode (`mode = "csv"`):**
   * Reads local scrobble history from `csv_filename` (default `"scrobbles.csv"`).
   * With `allow_stale_csv = true`, older CSV exports remain usable by treating the newest scrobble in the file as the reference date.
3. **Public Web Profile Mode (`mode = "web"`):**
   * Fetches and parses the public Last.fm profile page for `username` when API access is unavailable, rate-limited, or unconfigured.
4. **Saved Local Profile HTML / Snapshot (`profile_filename`):**
   * Just save your Last.fm profile page from your browser (Ctrl+S) into the folder and it parses your top artists/tracks offline.
   * Parses a locally saved Last.fm web page profile snapshot (such as `mylastfmprofile.html`, `.htm`, `.txt`, or `.mhtml`) placed in the project folder.
   * Works offline, in addition to or as a fallback alongside API/CSV sources, extracting top artists and tracks directly from the saved page.
  
#### How to Export Your Last.fm History as `scrobbles.csv`
You do not need an API key or a login to export your public scrobble history (just make sure your recent listening history is set to public in your Last.fm privacy settings):

1. **[Last.fm to CSV](https://benjaminbenben.com/lastfm-to-csv/)** *(fastest)* — Enter your Last.fm username, wait for the export to finish, and download the `.csv` file.
2. **[Last.fm Stats](https://lastfmstats.com/)** — Enter your username to load your stats, then use the **Export** button to save your scrobbles as a `.csv` file.
3. **Official Last.fm Data Export** — Go to your Last.fm **Settings → Privacy** page and request your personal data archive directly from Last.fm.

Once downloaded, rename the file to `scrobbles.csv` (or update `csv_filename` in `config.toml`) and place it inside the `tidal-my-radio` folder.

---

## Quick guide, how to run, CLI Flags & Automatic Scheduling

1. Go to the **Releases** section on the right side of this repository and download **`tidal-my-radio-release.zip`**.
2. **Extract (unzip) the archive** to a folder on your computer. You will get a `tidal-my-radio` folder containing all the scripts and files.
3. Open that extracted `tidal-my-radio` folder and run the starter file for your system:

* **On Linux:** open a terminal inside the extracted `tidal-my-radio` folder and run:
     ```bash
     start.sh install_daily.sh
     ./start.sh
     ```
*(If you get a "Permission denied" error depending on how you extracted the ZIP, run `chmod +x start.sh install_daily.sh` first. 

On your first run, the script creates a local Python environment (`.venv`), creates a starter `config.toml` file, and opens your browser so you can log in to your **TIDAL** account.

* To enable automatic scheduled runs afterwards, run `./install_daily.sh`.
*  `./install_daily.sh` installs a `systemd` user service and timer (`Persistent=true`, `RandomizedDelaySec=5m`) reading `schedule_interval_hours` and `schedule_daily_at` from `config.toml` (or accepting `<interval_hours> <HH:MM>` as arguments).
  

# **On Windows:** (requires Python 3 installed on the system)
Double-click `start.bat` to set up `.venv`, `config.toml` and run the generator. 
* double-click `install_daily_win.bat` to configure the Windows Task Scheduler task if you want automatic scheduled runs (`TidalMyRadioDaily`).

### CLI Flags
* `--login`: Authenticates with TIDAL and exits.
* `--dry-run`: Runs the full selection pipeline and prints tracklists/breakdowns without modifying TIDAL playlists.
* `--force`: Bypasses `min_hours_between_runs` and runs immediately.
* `--sync-schedule`: Syncs the OS scheduler (`systemd` timer or Windows Task Scheduler) with `config.toml`.
* `--help` / `-h`: Prints usage help.

---

## Security, Privacy & Transparency

* **Local-First Execution:** Everything runs locally on your machine; there is no third-party backend server collecting your playlists, listening history, or configuration.
* **Credentials & Personal Files Stay Local:** `tidal_session.json`, `config.toml` (which may hold a Last.fm API key), `radio_history.json`, `last_run.json`, CSV exports, and saved HTML profiles stay in your working directory and should never be committed to public repositories or included in release archives.
* **Inspectable Code & Safe Testing:** The script is plain, readable Python with no obfuscation. New users can inspect `my_radio.py` directly and run `--dry-run` first to verify exact behavior before touching any TIDAL playlist.

---

## Credits, Ecosystem & License

* **Author & Maintainer:** Matias Celentano (`tidal-my-radio`).
* (If you find this tool useful and it helps you better enjoy your music library, you can make a small donation here:
  https://ko-fi.com/maticel ;
Thank you so much for your help—it means a lot to me. Greetings from Argentina!)

* **Key Dependencies:** Built on `tidalapi` for TIDAL session/playlist management, `pylast` for Last.fm API access, and `beautifulsoup4` for local HTML profile parsing.
* **Ecosystem & Integration Notes:** Designed cleanly and modularly so it can be run standalone, forked, or adapted/integrated into desktop or media ecosystems such as **Tidaluna** (for example, as a background playlist/radio generator or plugin/worker).
* **Recommended License — MIT License:** Permissive, clear, and widely compatible with open-source desktop tools and plugins, allowing free use, modification, distribution, and integration with attribution.
  
## Disclaimer

`tidal-my-radio` is an independent, non-commercial, open-source hobby project created for personal use and community sharing. It is **not affiliated with, endorsed by, sponsored by, or officially connected with TIDAL or Last.fm**. All product names, trademarks, and registered trademarks are the property of their respective owners.

