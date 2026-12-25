# Changelog

## 4.1.0 | 2026-12-25 | new | Website

{gradient:violet}4.1 brings Wyld, our own Minecraft website, plus Partners, a new changelog, link previews for every page and a lot of polish.{/}

### Wyld

- {pill:green}New{/} [**Wyld**](https://minecraft.wya.tf): skins, servers, capes and player profiles for Minecraft, in the wya.tf style. Search by name and get suggestions while you type.
- **Skins:** real skins of real players with tags, charts and saved skins. Every skin has a 3D figure you can turn 360°, with standing, sneaking, walking, capes and elytra.
- **Servers:** a city where every tower is a real server. Add any address in the search to list it. Each server has a page with player graphs, record, uptime and hearts.
- **Capes:** all 53 official capes with name, year and how to get them, plus the wya.tf cape, which now moves with twinkling stars and a shooting star.
- **Profiles:** name history, skin history, capes, locator bar colour, commands, related players and sharing. Hover a skin or cape to try it on the 360° figure. Follow players and see Followers and Following.
- **Names:** search shows everyone who ever had a name. Names show as taken, banned, maybe free or free, with a countdown for banned ones. Use {glow:blue}Refresh name{/} on your dashboard to update a new name everywhere at once.
- **15 badges** next to the name, most of them automatic: Owner, Team, Mojang Crew, {mark}Verified{/}, Donator, Pioneer, Trendsetter, On Fire, Cape Collector, Shapeshifter, Rare Name, Legend, Partner, Alpha and <:bughunter:1577049499283497040> Bug Hunter.
- **Dashboard and Account:** overview with login streak, views, likes and a calendar. Choose one of 10 banners and colours, About me, up to 8 links, country and favourite server. Decide who sees last online, activity and follower lists, and hide old names, skins, capes or badges.
- Sign in with up to **3 Minecraft accounts** and switch between them. Every profile is always findable. If you hide an old name, searching it shows a “Hidden player” card.
- **Wyld Client:** sign in from the client, like with Discord. You see who asks and what they may read.
- **Legends:** Technoblade and Notch have their own About text, colours and Media with the official YouTube previews.
- Minecraft widgets on your wya.tf page use Wyld data now, with badges, followers, likes and recent skins for players, and rank, hearts, record and a 24-hour graph for servers.
- Read more in the [Help Center](https://help.wya.tf).

### Partners

- {pill:green}New{/} [**partners.wya.tf**](https://partners.wya.tf): discover projects we work with. The newest partner is on top, search by name, bio, genre or owner, sort and open a random partner.
- Every partner has a page with banner, picture, badges, genres, links as logos, up to 12 images and videos and “Similar partners”.
- Owners edit their partner page. Changes go live after approval, with old and new side by side.
- The partner owner gets the Partner badge automatically.
- New **Partner** Profile Widget: enter the project name and it shows the real partner card.
- Partners are in the navbar and the footer.

### Changelog

- The [changelog page](https://wya.tf/changelog) is new: big version on the left, a glass card on the right, tabs per area, filters, search and “Copy link” for every release.
- Animated text formats like {shimmer:violet}shimmer{/}, {glow:green}glow{/}, {gradient:sunset}gradient{/}, {pill:red}pill{/}, {key}key{/} and {spoiler}spoiler{/}, and Discord emojis <:verified:1577049733677973615> <:upvote:1577049831182966894> <:downvote:1577049919116546148>.
- The “What’s new” pop-up shows all of it as well.

### Profile

- {pill:gold}New{/} **Past usernames:** a clock on your profile opens every old name and how long you used it. Turn it off under Customize → Layout (accounts older than 7 days).
- Turn **Followers** and **Likes** off under Customize → Layout. Hidden lists are hidden for everyone.
- **Parallax** now tilts the whole card in 3D towards your pointer, with Intensity and Invert.
- Followers, Following and Likes on Wyld and wya.tf look and work the same.

### Link previews and Google

- Every shared link has its own preview image. Profiles show avatar, name, bio, badges and views. The status page and the changelog show their latest state. Your own share settings still win.
- Cleaner titles in previews, without “- wya.tf”.
- Every site (wya.tf, Help, Legal, Partners, Wyld) has its own sitemap, so Google finds the right pages in the right language.

### Accounts

- **Create a new account** straight from “Add account”. It joins your account menu at once.
- Owners can sign in with up to 10 accounts.
- **Bot accounts:** the new Bot badge marks official bots.
- The top right of the dashboard is tidier: View page, Profile and your account. Help center, Support, Notifications and Settings moved into the account menu.
- The “Confirm it’s you” and security check opens in the middle of the screen and can be cancelled.

### Profile Widgets

- Full rows count as 2 and half rows as 1, so Card and Bottom hold 4 each. New widgets are added as half rows when only one spot is free.
- New widgets land in “Your widgets” first, and you place them yourself.
- Scrolling text runs faster and never clips at the end, also on Discord game and song titles.
- Glass material is clearer, without a grey edge.
- The **Enter screen** switches itself on when your page has a song or a video background.

### Improved

- “Last seen” counts in seconds, minutes, hours, days, weeks, months and years, and keeps counting on an open page.
- A big drop in downloads from Backblaze. Uploads stay on the server after the first load, so pages are faster.
- Images from your own Backblaze bucket show up even when ours has reached its daily limit.
- The server warms up before the first visitor and shows older data at once, so nobody waits for the database.
- Minecraft head, figure and skin drawing is faster.

### Removed

- The welcome tour.
- The switch “Show me in the search” on Wyld. Every profile is always findable, but old names can be hidden.

### Fixes

- Uploads of songs, backgrounds and badges no longer fail with “Some pieces went missing”.
- Authenticator app and passkeys can be added when only email codes are on. Errors in settings are visible again.
- The Enter screen is always visible and no longer stays black. Top-10 previews on the home page no longer stay black.
- Layout page: theme, material and card options react again.
- The account menu cards no longer flicker when you move the mouse. The theme switch plays the iris animation in the dashboard too.
- GitHub shows the latest data or name and picture when its limit is reached.
- The Discord server card shows the green online dot again.
- The changelog no longer shows a release twice.

{reveal}Thank you for being part of wya.tf.{/}

<:bughunter:1577049499283497040> Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 4.0.0 | 2026-12-22 | new | Website

{gradient:blue}4.0 is the biggest update since the relaunch.{/} Profile Widgets, several profiles per account, a new account area, a ticket-based support system, a new home page and a rebuilt Discord server, plus a lot of polish everywhere.

### Profile Widgets

- {pill:green}New{/} page under Profile → [**Profile Widgets**](https://wya.tf/dashboard/profile/widgets). Add up to 10 widgets, sort them by drag and drop, switch them on and off, and style each one (accent colour, text colours, opacity, border, corner radius, background image with blur).
- {glow:blue}35 widget types{/}: Discord (presence, badges, server), GitHub (user, organization, repository), Modrinth, Pinterest, Valorant, Steam, Xbox, Twitch, Kick, Spotify (track, album, playlist, artist, user), TikTok, Twitter, Telegram, Roblox (player, group, game), YouTube, Chess.com, Minecraft (player, server), Audio player, Time, Weather, Crypto wallet and Custom card.
- Two places on your page: **Card** (inside your profile card) and **Bottom** (below it, tilting with the card), up to 4 widgets each. Choose the size (full row, half row, centred, tall) and the alignment, and see a live preview for each place.
- Cards are compact and every title, subtitle and stats line stays on one row. Long lines glide sideways and pause. They stay still if your device asks for reduced motion.
- Every platform has its own verified tick in its own colour.
- **Discord:** badges come straight from Discord and update on every refresh. Last seen, account age badge, server tag with its icon and the banner are supported.
- **Crypto wallet:** real balances including tokens on Ethereum, Polygon, Base, Optimism, Arbitrum, Gnosis, Scroll and zkSync, plus Solana. Private keys and seed phrases are rejected.
- **Xbox:** gamertags with special characters work, with presence, years on Xbox and a public-profile fallback.
- **Valorant, GitHub, Steam:** show or hide the lists and limit how many entries appear.
- Clicks on your widgets are counted and show up as **Top widgets** in your overview.
- The **Audio player** widget replaces the global player while it is active.
- Old cards are converted to widgets where an equivalent exists. Fortnite, Bluesky, Reddit, Snapchat, SoundCloud, AniList, Letterboxd, itch.io and the website widget are gone.

### Several profiles per account

- Account → [**Profiles**](https://wya.tf/dashboard/account/profiles) is rebuilt as a table with search and sorting. Create, rename, duplicate, delete and switch profiles.
- **Active** is the profile visitors see. **Editing** is the profile you work on. They can be different, so you can rework one in peace while the other stays online.
- A new profile starts clean. Duplicating copies everything.
- You can have 3 profiles. With your own Backblaze bucket it is 6, and donations add more, up to 10.
- A profile chip at the top right lets you switch quickly.
- **Aliases** can pick which profile they show, or have their **own page**. Aliases can be hidden from your page and shown again at any time.
- Aliases from the team are marked “Given by the team”.

### Account area

- New [**Account**](https://wya.tf/dashboard/account/settings) page with seven tabs: [Names](https://wya.tf/dashboard/account/settings/names), [Security](https://wya.tf/dashboard/account/settings/security), [Connections](https://wya.tf/dashboard/account/settings/connections), Sessions, Interface, Standing and Danger zone.
- **Security** is new: protection level, authenticator app with a QR code, passkeys, backup codes and your activity history. You can also get a **code by email**.
- **Connections:** log in and link with **GitHub** and **Microsoft**. Link Minecraft with a one-time code from our small verification server; we only keep your name and UUID.
- **Standing** shows your standing on the website and on Discord, plus warnings.
- Deactivate or delete your account from the Danger zone.
- Security checks (Cloudflare Turnstile) protect login, registration, recovery and sensitive account steps.
- “Confirm it’s you” also accepts a passkey.
- You can be signed in with up to 2 accounts at once. A 25 € crypto donation raises it to 4.

### Storage and your own Backblaze bucket

- Every account gets **200 MB** on our storage across all profiles.
- Connect your **own Backblaze B2 bucket** under [Connections](https://wya.tf/dashboard/account/settings/connections) (see the [guide](https://help.wya.tf/docs/backblaze)). We test it, store the key encrypted and never show it again. Uploads then go to your bucket and don’t count against the 200 MB.
- The new [**Storage**](https://wya.tf/dashboard/account/storage) tab shows your usage, a file browser with preview, replace, rename and delete, a 12-month history and a table per profile.
- Files that nothing uses anymore are removed when you delete a profile or an alias.
- Upload hints now say what is recommended (for example “under 1 MB” for avatars) and show the maximum separately.

### Donations

- New, cleaner [**Donate**](https://wya.tf/donate) page with two steps: send, then confirm.
- Totals unlock rewards for good: **10 €** for 15 profile widgets, **25 €** for 4 accounts, **50 €** for 350 MB storage and **100 €** for an own page on aliases without your own bucket.

### Look and customisation

- New [backgrounds](https://wya.tf/dashboard/profile/assets/background): set one per device (all, desktop or mobile), choose rotation and a **blur slider** for each. Backgrounds with sound play it through the small player automatically.
- Your own [cursor](https://wya.tf/dashboard/profile/assets/cursor) can be a GIF or an image, with a live preview of size and hotspot.
- New materials (under [Customize → Layout](https://wya.tf/dashboard/customize/layout)): **Glass, Liquid Glass, Satin, Obsidian, Solid and Outline**. Outline is fully see-through. Materials also apply to the music card and widgets.
- The **credit card** layout is bigger. Draw your own signature, hide the Turn over and Front buttons, and choose the arrival effect.
- {pill:gold}New{/} **Light mode** for the whole website, and a settings gear for theme and language.
- {gradient:sunset}8 languages{/}: English, Deutsch, Русский, Español, Français, Português, العربية (right to left) and Italiano, with their own address prefix such as `wya.tf/de`.
- Small **(i)** hints at unclear options. Fewer tooltips overall.
- The white haze in the starry background is gone.
- A **View profile** button at the top right opens the page you are editing.
- Public profiles get a small “Create your own page” pop-up for visitors who are not logged in. Report button and footer are gone from profiles. Smooth fades between profiles.

### Links

- [**Links**](https://wya.tf/dashboard/profile/links) is rebuilt: Your links and Customize tabs.
- Add links with a platform picker with search and categories, a fixed address prefix per platform (just type the name or ID), variants such as Discord server or user, text-only links that copy on click and **custom platforms** with your own icon.
- Customize monochrome icons, glow, colour, size, shape, spacing and hover effects with a live preview.
- Drag to sort with animation. Link menu: edit, disable, copy, delete.

### Projects

- New page under Profile → [**Projects**](https://wya.tf/dashboard/profile/projects). Add up to 25 projects with a logo, title, address, description and tags (skills or your own). Sort them by drag and drop, disable or delete them.

### Support and tickets

- [**Support**](https://wya.tf/dashboard/support) is now a ticket system. [Open a ticket](https://wya.tf/dashboard/support/new) for Support, Bug report <:bughunter:1577049499283497040>, Verification, Report user and Scam report, with attachments (images only).
- The ticket page works like a chat. You get a notification for every reply.
- Banned accounts can still open an **appeal**.
- <:verified:1577049733677973615> Verified and Partner badges can be applied for with one click on the [Badges page](https://wya.tf/dashboard/profile/badges).
- Team panels (Helper, Admin, Owner) are rebuilt and live under **More** at `/dashboard/<panel>`. Each panel has its own quick search.
- Press {key}Ctrl{/} + {key}K{/} in a panel for its quick search. Click a name or picture in a ticket to see a **mini profile**.
- The team can send news by email. You can switch **News by email** off at any time, and every mail has an unsubscribe link.

### Notifications and header

- New top bar: Help center, Support, notification bell, settings gear and your account chip with a menu.
- Notifications are rebuilt: a dropdown with “Mark all read”, and a [full page](https://wya.tf/dashboard/notifications) with search, filters and a menu per row. Each kind can be turned off, except security, moderation and account notices.
- New notices: release notes, view milestones and link-limit hints.

### Home page and leaderboard

- New [**home page**](https://wya.tf) with a live carousel of top profiles, real features and widgets, pricing (Free, Own Backblaze, Donation) and an FAQ. The top-10 previews are ready before you arrive.
- The [leaderboard](https://wya.tf/leaderboard) is cleaner: a podium, a compact list and search by username. It shows only the badges people show on their own page.
- [Help Center](https://help.wya.tf), [Docs](https://help.wya.tf/docs) and [Legal Center](https://legal.wya.tf) are rewritten for the new dashboard. The team can edit them, and every page shows when it was last updated.
- The [**Compare**](https://wya.tf/compare) page is new.

### Discord server

- The server sets itself up: roles, categories and channels.
- **Tickets** with menu, form and private channel, claim and close, priority. When a ticket closes, the whole conversation is saved as an HTML transcript for the team.
- **Levels** with level roles, `/rank` and `/leaderboard`.
- `/giveaway`, `/poll` and `/suggest` with <:upvote:1577049831182966894> and <:downvote:1577049919116546148> votes.
- Auto-mod and anti-raid with a lockdown mode and team alerts.
- A role menu for ping roles and a new welcome image with your member number.
- Fewer emojis, cleaner log cards and a new Rules card.

### Removed

- **Winter Event** (calendar, snow, lights, banner). The items you earned stay as normal items, and everyone received every reward. The Christmas 2026 badge stays.
- **Live editor** and **Templates** (including the old Analytics and Aliases pages in the dashboard). Links to them now go to [Overview](https://wya.tf/dashboard) and [Account → Names](https://wya.tf/dashboard/account/settings/names).
- The old cards and the Cards block in sections, the old Settings page and the **Yapin’** connection.

### Fixes

- Backgrounds meant for phones no longer show on desktop. The file type shown for cursors and backgrounds reads the real file.
- Half-width widgets show as half rows again. The widget preview no longer reloads or flickers. Dragging no longer jumps back and forth.
- Christmas decorations draw correctly in the avatar picker.
- Moving between profiles, comments and follower lists is a clean page change.
- The online dot at the avatar is no longer cut off.
- Typing an account in the widget editor waits for a pause before searching.
- Better images: profile pictures, logos and icons in cards never get a frame, and Minecraft busts and YouTube thumbnails are not cropped.

{reveal}Thanks for being part of wya.tf.{/}

<:bughunter:1577049499283497040> Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)

