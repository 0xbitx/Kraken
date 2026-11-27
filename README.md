<p align="center">
<img src="logo.png" width="300" height="300">
</p>

<h1 align="center">KRAKEN</h1>
<h3 align="center">Real-world phishing. Simple by design.</h3>

<p align="center">
KRAKEN is a phishing simulation framework for authorised security awareness exercises. It serves bundled brand login pages over PHP, captures what a test user submits, builds masked links and QR codes, and keeps every record inside the campaign it belongs to. No account. No telemetry. No cloud.
</p>

## WEBSITE: https://0xbitx.github.io/Kraken

### OVERVIEW
KRAKEN runs a small PHP server that serves the template you pick, and a native console that launches it, publishes the link, watches the form submissions arrive and files every record under a campaign. You never leave the desktop window, and nothing leaves the machine unless you start a tunnel.

Start a session, name the campaign it belongs to, and choose a template. The console fills in that platform's own URL as the mask, offers a keyword path, and can shorten the published link through ten public shorteners in parallel, plus t.ly when you save its API key. A QR code is generated for phone-based targets. The Email view sends the same link with a branded body per platform, or a body you write.

**Highlights**

* 23 bundled login templates
* Credential, PIN and OTP flows
* Campaign workspaces
* Masked links and QR codes
* Email delivery with per-recipient results
* CSV / JSON exports scoped to the campaign
* Local-first: no account, no telemetry, no cloud

### SCREENSHOTS
<p align="center">
<img src="screenshots/dashboard.png" alt="KRAKEN dashboard with the campaign workspace and live session" width="100%">
</p>
<p align="center">
<img src="screenshots/templates.png" alt="KRAKEN template library" width="49%">
<img src="screenshots/session.png" alt="KRAKEN active session with the masked link and QR code" width="49%">
</p>
<p align="center">
<img src="screenshots/captures.png" alt="KRAKEN captures table" width="49%">
<img src="screenshots/email.png" alt="KRAKEN email composer" width="49%">
</p>

### CONSOLE
A native desktop dashboard with the density of a terminal and the detail of a full evidence table.

Launch a session, pick a template, publish the link and watch records arrive in one window. The dashboard keeps the campaign in scope, shows the active session and its masked links, and puts captured usernames, passwords, phone numbers, PINs and one-time codes into a filterable evidence table.

* Per-campaign evidence
* Live capture refresh
* Copy-ready masked links
* SMTP delivery reports

### FEATURES

**Campaign workspaces.** Every session starts inside a campaign, and the campaign is the grouping key for the whole exercise. One campaign can hold many sessions and templates, every record stays separated by it, and the status bar scopes the dashboard, the session view and the Captures page to whichever one you chose.

**Live capture.** Form submissions are parsed as they land: username and password, phone numbers, PINs and one-time codes. New records appear in the table within a second, the badge count updates, and every capture is appended to a JSONL file so it survives a restart or a removed session log.

**Masked links.** Pick a template and the console fills the mask field with that platform's own URL. Ten keyless public shorteners are contacted in parallel, plus t.ly when its API key is saved, and each working link is wrapped so the address bar reads as the brand while the short link after the separator is what actually opens. Copy buttons for every link, and the console never opens them itself.

**QR codes.** The active link is rendered as a scannable QR code for phone-based targets, both in the session view and as a downloadable PNG. The generator keeps the code local: no third-party QR service ever sees the simulation link.

**Email delivery.** Every bundled platform has a branded body, plus three generic IT notices. Recipients are rendered per address with `{{link}}`, `{{email}}` and `{{campaign}}` placeholders, delivery runs in a background worker with per-recipient results, a configurable delay and a batch limit. The link picker only offers masked links from the running session.

**Template library.** 23 bundled PHP login pages across social, streaming, finance, shopping, email and developer brands, with credential, PIN and OTP flows. Each card shows its category, file count, size and flow before you launch it, and the whole set is on disk so you can read every line first.

**Desktop console.** The launcher hosts the dashboard in a native pywebview window and owns PHP and the cloudflared tunnel as child processes, so closing the window stops the session. PHP and cloudflared are terminated together, and a stale-process check runs at launch.

**Scoped exports.** CSV and JSON exports follow the campaign and session currently shown on the Captures page, and the CSV carries `campaign` and `session` columns so exported data stays separated. Clear one session without touching the rest, or delete all data when the exercise is over.

### TEMPLATES
23 brands. Five ways to capture.

**Bundled brands:** TikTok, Facebook, Instagram, Instagram Follow, Uber Eats, Gmail, Netflix, Amazon, WhatsApp, LinkedIn, Spotify, GitHub, PayPal, Telegram, X, WordPress, Snapchat, ProtonMail, Stack Overflow, eBay, Twitch, Cryptocurrency, Pinterest.

**Flows:** Credential, OTP, PIN, Phone number, Email, QR / mobile.

Templates are ordinary PHP pages. Read them before use, adapt the copy for your organisation, and remove any brand you are not authorised to reference. A template only serves while a session is running.

### INSTALL
One release binary, plus PHP CLI and a GTK desktop. Nothing is compiled and nothing is hosted.

1. **Download the release binary**

   ```bash
   curl -fsSL https://github.com/0xbitx/Kraken/releases/latest/download/kraken -o kraken
   chmod +x kraken
   ```

   The binary already contains the console, dashboard and templates.

2. **Install the system packages**

   PHP serves the templates; GTK and WebKitGTK draw the native window.

   ```bash
   # Debian / Ubuntu / Kali
   sudo apt install php-cli python3-gi gir1.2-webkit2-4.1

   # Fedora
   sudo dnf install php-cli python3-gobject webkit2gtk4.1

   # Arch Linux
   sudo pacman -S php python-gobject webkit2gtk-4.1
   ```

3. **Launch KRAKEN**

   ```bash
   ./kraken
   ```

   The console opens and PHP serves the selected template on a loopback port.

4. **Name the campaign**

   Start a session inside a campaign, pick a template and publish. The mask, masked links and QR code are prepared for you; cloudflared publishes the public link.

**Self-contained by default.** The release binary embeds the console, dashboard and templates. cloudflared is downloaded automatically for the public link, and QR codes only need the optional `qrcode` package.

### WORKFLOW
A complete first exercise in five steps.

**You need:** written authorisation, a named sponsor, a defined audience and a date window. Never target people who have not been told the exercise is happening.

1. **Agree the brief.** Record the sponsor, the audience, the scenario and the date window in writing. Decide in advance what will be measured and what will be deleted.
2. **Create the campaign.** Open the dashboard and start a session with the campaign name. Every record, export and email from now on belongs to it.
3. **Prepare the scenario.** Choose the template, review its files, set the mask and keyword, then write or pick the email body for the target group.
4. **Publish and watch.** Share the masked link or QR code, or send the email batch. Submissions appear in the session table as they arrive.
5. **Debrief and delete.** Export the campaign, write the findings, tell the participants, then clear the session and delete the data.

> **Consent and legality come first.** Phishing simulation is only lawful with explicit written authorisation from the organisation whose people you are testing, and only for the scope that document names. Never collect real credentials you do not need, never reuse captured passwords, and delete the evidence when the debrief is done. Testing people or systems you do not control is illegal in most countries.

### PRIVACY
Captured credentials stay on your machine.

Sessions, captures, settings and SMTP credentials live in the local data directory under your control. There is no account, no telemetry and no cloud backend. The dashboard and the template server bind to loopback, and every parsed capture is appended to a JSONL file so records survive a restart.

The cloudflared quick tunnel is the only path off the machine and is started per session. Email delivery uses the SMTP relay you configure, with credentials stored in a mode-600 file that is never returned to the dashboard.

* **No cloud.** No hosted service, no account and no telemetry. The console is a local process.
* **Loopback by default.** The dashboard and template server bind to loopback only. Publishing is a deliberate action.
* **Campaign isolation.** Views, filters and exports are scoped to one campaign, so two exercises never mix their evidence.
* **You delete the data.** Clear a session, clear a campaign's records or remove everything from the Captures page when you are done.

### TECHNICAL REFERENCE

#### Data directory

Settings, captures, the webview profile and the downloaded cloudflared binary live in `~/.local/share/kraken` (`$KRAKEN_HOME` overrides it). Every capture the dashboard parses is also appended to `captures.jsonl` there, so the received data survives a restart, a new session or a removed session log and can be restored by session id.

Useful environment variables: `KRAKEN_HOME`, `KRAKEN_PORT`, `KRAKEN_BIND`, `KRAKEN_TEMPLATES` and `KRAKEN_ALLOW_DEBUG=1` for a debuggable release build.

#### Campaigns

The campaign selector in the status bar is global. It scopes the dashboard, the session context and the Captures page, and the console remembers the last choice on this machine.

* The dashboard's **Campaign workspace** lists each campaign with its session and capture counts. Choose a card to switch the global context, or use **New campaign** to launch into a fresh name.
* **Start a session** from a campaign view pre-fills that campaign. The launch dialog also lists existing campaigns: picking one continues it, while typing a new name creates a campaign. When a session is running, its campaign becomes the active context until you choose another one.
* Campaign names are normalised to a stable id (lowercase, punctuation and repeated spaces become `-`), so "Q4 Finance" and "q4  finance" belong to the same campaign. A name needs at least one letter or number, and **Unassigned** is reserved for sessions started without a campaign. Non-Latin names receive a stable generated id instead of collapsing into the Unassigned bucket.
* The Captures page shows only the selected campaign. Session chips narrow the evidence to one session, while **All sessions** aggregates the whole campaign. Choosing **All campaigns** shows everything and adds campaign/session columns to the table.
* CSV and JSON exports follow the current campaign/session selection, and the CSV includes `campaign` and `session` columns so exported data stays separated.
* **Clear session** empties only the selected session. Campaign-wide data is never cleared from the Captures page; **Delete data** removes everything.

The campaign name is stored as `campaign` and `campaign_id` in `session.json` and in each `captures.jsonl` record, with the legacy `title` field kept in sync.

#### Automatic link masking

Masking is part of the creation flow, not a separate screen. Choosing a template in **Start a simulation** fills the mask field with that platform's own URL (for example `https://www.facebook.com`); the mask and optional keyword can still be edited before launch. When cloudflared publishes the session, the tunnel URL is shortened automatically and each working short link is masked with the platform display URL; the session view lists every masked link plus its short link with copy buttons.

Ten keyless public shorteners are contacted in parallel: spoo.me, shrtr.top, r3rr.com, TheURLShortner, URLVanish, asus.lol, Blinkhop (zou.sh), zip1.io, a777.lt and ShrinkRL (g.shrinkrl.com). These are the providers that accept Cloudflare quick-tunnel links; is.gd, v.gd, da.gd, clck.ru, zws.im, TinyURL and urlshort.at were tested against a live `trycloudflare.com` session and rejected it with HTTP 400 (blacklist), so they are not offered. New providers are only added after their short link has been confirmed to redirect to the live tunnel.

t.ly is an optional eleventh provider because every request needs a personal API key. Save the key in **Settings → Link tools**; it is stored in `settings.json` with mode `600` and is never sent back to the dashboard. While a key is saved, t.ly runs first in the fan-out so its branded link becomes the session's primary masked link, and the ten keyless providers stay available as fallbacks. t.ly links expire after three days.

Masking splits the display URL into a domain (`https://www.tiktok.com`) and a keyword (`login`, the path plus query and fragment), then wraps each working short link as `<domain>⧸<keyword>@<short-link>`. Browsers ignore everything before the final `@`, so the short link after it is what actually opens while the address bar reads as the platform. Separators in the keyword are replaced with look-alike characters so they cannot end the URL authority. The console only builds and displays links; it never opens them. The backend lives in `kraken/linkmask.py` and is exposed through `GET`/`POST /api/linkmask`.

#### Email delivery

A company-level exercise can mail the simulation link from the Email view. Every bundled platform has its own branded body (TikTok, PayPal, Amazon, Netflix, GitHub and the rest), plus three generic IT notices; starting a session selects that platform's email automatically. Pick a body or write your own (subject, HTML body, plain-text fallback), add recipients one per line or comma separated, and send. Bodies are rendered per recipient with `{{link}}`, `{{email}}` and `{{campaign}}` placeholders, and delivery runs in a background worker with a 0.8 s status poll, per-recipient results and a configurable delay plus batch limit. Custom bodies can be saved and reused from the same screen. The link picker stays empty until a session is running; when that session has masked links, those are the only choices, so an email cannot fall back to a raw tunnel or shortener URL. Sending also re-checks the selected link against the live session on the server.

Inline SVG is not usable in email (Gmail strips `<svg>` and Outlook does not render it), so bodies use a PNG icon through the `{{icon}}` placeholder. Each platform resolves one automatically: your own `$KRAKEN_HOME/email_icons/<platform>.png` first, then a raster logo bundled with the simulation template (an SVG logo is rasterised through ImageMagick or rsvg-convert when installed), otherwise a generated badge with the platform mark and colour. Sent messages carry the icon as an inline CID attachment, and the composer preview loads it from `GET /api/email/icon/<platform>.png`, so nothing is fetched from a third-party host.

SMTP credentials live in `email.json` in the data directory with mode `600`; the password is never returned to the dashboard, and an empty password field keeps the stored one. Gmail-style app passwords work with SSL on port 465, and STARTTLS or a plain local relay can be used instead. The backend is `kraken/mailer.py` (`GET /api/email`, `POST /api/email/settings`, `POST /api/email/templates`, `POST /api/email/send`, `GET /api/email/status`, `POST /api/email/test`). Send only to recipients you are authorised to test.

### TESTED ON FOLLOWING
* Kali Linux
* Parrot OS
* Ubuntu

## Support

If you find my work helpful and want to support me, consider making a donation. Your contribution will help me continue working on open-source projects.

**Bitcoin Address: `36ALguYpTgFF3RztL4h2uFb3cRMzQALAcm`**

### DISCLAIMER
TO BE USED FOR EDUCATIONAL PURPOSES ONLY

The use of KRAKEN is the COMPLETE RESPONSIBILITY of the END-USER. Developers assume NO liability and are NOT responsible for any misuse or damage caused by this program.
