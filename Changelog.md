# Changelog

## 2.1.0 | 2026-12-06 | update

> **Christmas Event 2026 is here.** For the first time, wya.tf has a seasonal event: a winter look across the site, an advent calendar with 24 doors and a mythic badge that can only be claimed this year.
> **[Open the event](https://wya.tf/winterevent)**

### Christmas Event 2026
This is our very first event, and we wanted it to feel like more than a bit of snow on top of the site. It has its own page, which you can reach through **Event** in the navbar or **Winter event** in your dashboard sidebar. There you'll find the badge, the calendar and a countdown to the next door. You can look around without an account, but you need to be signed in to claim anything.

### Advent calendar
A new door unlocks every night at midnight (German time) from December 1 to December 24. Behind the doors you may find alias tokens, name effects, avatar frames, backgrounds, cursors and more. We won't tell you which door holds what, so you'll have to open them yourself. Door 24 keeps something special for the end.

- **Missed a day?** No problem. All earlier doors stay open until **December 24, 23:59**
- **Yours to keep:** everything you unlock stays on your account after the event has ended
- **Works on your aliases:** unlocked cosmetics can be used on your main page and on your alias pages
- **Easy to equip:** once unlocked, an item shows up in the editor, ready to use

### Christmas 2026 badge
To mark the first event on wya.tf, we made a badge with the rarity **Mythic**: an icy blue snowflake that shows next to your name. Claiming it takes a single click, either on the event page or in the editor under **Badges**. It is available until **December 31, 23:59** (German time). After that it can no longer be claimed, but if you have it, it stays yours.

If your Discord account is linked to wya.tf and you have claimed the badge, you also receive a matching role on our Discord server. The order doesn't matter, so linking Discord later works too.

### Winter look
Snow now falls across the public pages, string lights hang below the navbar and the footer is covered in a soft snowdrift. We kept it away from the places where it could get in your way: your **public profile looks exactly the way you designed it**, and the dashboard stays as clean as before. If you'd rather have no snow, you can switch it off in the footer. If your device is set to reduce motion, there is no snowfall.

### Notifications
The notification bell now tells you much more about what's happening on your page.

- **Comments and replies:** see who commented on your page or answered you
- **Hearts and pins:** know when a comment of yours gets a heart or is pinned
- **Page likes:** these stay **anonymous** and are bundled together, so your bell doesn't fill up. Dislikes never send a notification
- **Rewards and reminders:** get a confirmation for new rewards and a hint when a new door is waiting

New notifications also come with a short, quiet sound. In your notification preferences you can change the volume, test it, turn it off completely or disable single categories. Everything stays inside the bell, and none of these new notifications are sent by email.

### Leaderboard
The leaderboard now shows exactly **10 places per page**, with the top three counting towards the first page. The page controls and the number of entries are always visible, and you no longer have to scroll inside the ranking card.

> Found a bug or something that looks off? [Report it here](https://wya.tf/dashboard/bugreport). We hope you enjoy the event, and happy holidays from wya.tf.

## 2.0.0 | 2026-12-06 | release

> **wya.tf 2.0 is here.** This is a full release, not just an update: a rebuilt dashboard, fully separate alias profiles, sections you can fill with anything, a new music player look, new cards, the **Developer Portal** (beta) and much more. Read the sign-in note at the bottom first.

### Dashboard and overview
- The **Overview** is new. Switch between **7 and 30 days**, see how your views compare with the week before, and hover the chart for exact numbers
- New **Top countries** (with flags) and **Top sources** show where your visitors come from
- Long lists (Notifications, Analytics, Security devices and more) now **scroll inside their card** instead of stretching the whole page
- Big numbers are shorter everywhere: **1.2K, 15K, 1.5M, 2.5B**
- Tooltips no longer get cut off at the edge of a card and work with the keyboard and on touch

![The new overview](/assets/overview.png)

### Aliases are now real profiles
- An alias set to **Own page** is now a completely separate profile with its **own links and its own bio**
- When you switch an alias to Own page, you choose what to start from: your main page, another alias or an empty page
- New **Links** button on every alias, and a profile switcher in the sidebar that shows which profile you are editing
- Changes to an alias page show up live on open copies of it
- Aliases given to you by the team no longer use up one of your alias tokens

### Customize
- **Skills**, **Links** and the **Music player** can now each be moved into a section
- Sections can be a glass card or **outside the card** (no frame), and links can sit inside your main card
- **Music card in every layout**: in the main card, in a corner dock and inside a section. Long titles no longer break and the seek bar and volume are no longer squeezed
- A text colour you pick is now used exactly as picked (white stays white)
- If you save in one tab, your other open tabs notice. A clean tab reloads itself, a tab with unsaved changes warns you first

### Lyrics design
- Pick one of **five lyrics designs** under Customize → Music: **Classic**, **Focus**, **Karaoke**, **Scroll** and **Ticker**
- A player in a corner always shows the small ticker
- Audio, cover, title, artist and lyrics are saved separately for every song

![Choose your lyrics design](/assets/lyricsdesign.png)

### Cards
- New **Chess.com** card: title, ratings, win/loss record and your latest games
- The card picker with search, a live preview and the **Small** and **More details** looks stays, and works for every card
- Followers, views and other counts on cards use the new short number format

![The card picker](/assets/cards.png)

![Live preview of a card](/assets/preview-card.png)

![The Chess.com card](/assets/chesscard.png)

### Developer Portal (beta)
- New site: **create.wya.tf**. Create apps with **Log in with wya.tf**, get API keys for your own data, set up webhooks and try everything in the API Explorer
- Rebuilt like a real developer portal: top bar, left menu, an app switcher, Applications with search, sorting and small or large tiles, and the pages General Information, OAuth2, Webhooks and Insights
- Upload your **app icon** as a picture. No address needed
- Add and remove **redirect addresses** one at a time, each change saves right away
- A bar warns you about unsaved changes
- **This is a beta.** Features, endpoints and limits can change or break without notice, so don't build anything critical on it yet
- New documentation at **docs.wya.tf**: Developers (Concepts, Build a stats bot, Receive webhooks, Troubleshooting, Go-live checklist and more) and plain **Guides** for everyone (Get started, Usernames and visibility, Links, Customize, Cards and sections, Music and uploads, Analytics and leaderboard)

### New look
- A new **navbar**, a white **logo** everywhere and a calmer **footer** with a System Status button
- The animated background wave is gone. One still picture now replaces it, so pages feel lighter
- The **home page** has a new hero, the top 10 pages next to the claim box, a FAQ and live previews
- New **Status**, **Features** and **Compare** pages. The status page now also checks the platforms behind the cards
- Footer, Help Center, legal pages and docs got a slimmer bottom bar and matching top bars

![The new footer](/assets/footer.png)

### Comments, speed and files
- **Comments** open much faster. They load in pages of 30 with a "Show more comments" button, and the window and replies now open with smooth animations
- Profile pages load a stylesheet about **half the size** of before
- Uploaded pictures, music and videos are now delivered through **cdn.wya.tf**. Old links keep working, and audio can be skipped through and resumed

### Promo codes, badges, Help Center (from 1.1.5, still here)
- Redeem codes on **promo.wya.tf**
- Developer badges in green, blue and C
- Help Center on **help.wya.tf** and legal pages on **legal.wya.tf**

### Sign-in on subdomains
- Your sign-in now works on **help.**, **legal.**, **status.**, **promo.**, **create.** and **docs.**
- **Important:** if you are signed in already, **sign out normally on wya.tf and sign in again**. After that you are signed in on all subdomains

> Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 1.1.5 Beta | 2026-12-03 | update

> Cards got a big upgrade: a new **card picker** with search, a **live preview** and two looks for every card. Plus promo codes, a calmer status bot, a cleaner Help Center and a new footer. Try it in [Customize → Cards](https://wya.tf/dashboard/customize#cards).

### Cards
- New **card picker** with a search field and categories like Video & Streaming, Gaming, Communities and More
- Cards you already have on your page are greyed out
- Pick a card, enter your link or username and see a **live preview** before you save

![The new card picker](/assets/cards.png)

- Every card now has two looks: **Small** (picture, name and one line) and **More details** (followers, posts, live status and more)
- The preview shows both looks exactly like they appear on your page

![Live preview of a card](/assets/preview-card.png)

- New cards: **itch.io**, **Letterboxd** and **Website** (favicon, title and description of your site)
- Cards that can't load data fall back to a simple card with logo and name
- Card data is cached for a short time, so your page stays fast

### Promo codes
- New site: [promo.wya.tf](https://promo.wya.tf). Sign in with your wya.tf account and redeem a code
- Codes can give **alias tokens**, **badges**, **profile views** or a Discord role
- Every code can be used once per account
- New codes appear as a card in the Discord server and show how many uses are left

### Badges
- New **Developer** badge icons: Green, Blue and C developer. Pick them under [Customize → Badges](https://wya.tf/dashboard/customize#badges)

### New footer
- The footer is smaller and cleaner: logo, a **System Status** button that opens [status.wya.tf](https://status.wya.tf), and four columns (General, Resources, Contact, Legal)
- New links for Leaderboard, Changelog, Giveaways and **Redeem code**

![The new footer](/assets/new-footer.png)

### Help Center and legal pages
- [help.wya.tf](https://help.wya.tf) has been rewritten: **24 articles** with up-to-date info
- New articles: **Sections**, **Comments**, **Notifications**, **Promo codes** and **API**
- Updated articles: Password (change your email and download your data), Security, Music uploads, Cards, Badges and Troubleshooting
- **Terms, Privacy, Copyright, Guidelines, Imprint and Contact** now live on [legal.wya.tf](https://legal.wya.tf), in the same style as the Help Center
- Old links like `wya.tf/l/terms` and `wya.tf/h/center` forward to the new addresses automatically
- The leaderboard moved to [wya.tf/leaderboard](https://wya.tf/leaderboard)

### Sign-in on subdomains
- You can now stay signed in on **help.**, **legal.**, **status.**, **promo.** and the other wya.tf subdomains
- **Important:** if you are signed in already, **sign out normally on wya.tf and sign in again**. After that, you are signed in on all subdomains too

### Status bot
- The Discord status bot is much quieter: all services that go down at the same time now share **one report** instead of one message each
- The report updates itself when services come back, and ends with one short "Fixed" message
- Fewer false alarms: an alert now needs three failed checks in a row, and none are sent right after an update
- `@everyone` is only used for a major outage, at most once an hour

### Changelog
- **Pictures in the changelog**: screenshots now show up here and in the dashboard window. Click a picture to open it in full size

### Bug fixes
- Fixed aliases that were given to you by the team using up one of your alias tokens
- Fixed some card pictures not loading

> Found another bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 1.1.2 Beta | 2026-12-02 | update

> Your badges can now look the way you want. Pick another **icon** for a badge in [Customize → Badges](https://wya.tf/dashboard/customize#badges). Plus: two-factor authentication is now complete.

### Badge icons
- Some badges now come with several icons to choose from
- Under the badge there is a new **Choose icon** section that opens and closes
- Every icon has a **live preview**, big and small, exactly like it looks on your page. Animated icons move in the preview too
- One click picks an icon, **Default** brings the normal one back
- Your pick shows on your page next to your name, in the badge card, in the badge window and next to your name in comments
- **Verified** has five new icons: Animated verified, Roblox check mark, White verified, Cyan verified and Purple verified

### Two-factor authentication
- **2FA is now complete.** Before, the second step only protected a few important things and was kept minimal
- It now covers your whole account, so your authenticator app and backup codes protect every sign-in and every sensitive change

### Improvements
- Badge pictures are smaller and load faster

> Found another bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 1.1.1 Beta | 2026-12-02 | update

> wya.tf now has its own **address book**: files, a public API and a live status page, each on its own subdomain. Plus a Discord status bot and real emails from wya.tf. Check it out at [status.wya.tf](https://status.wya.tf).

### Subdomains
- **cdn.wya.tf** serves files: pictures, fonts, cursors, music, backdrops and the site's own CSS and JS
- New uploads get a `cdn.wya.tf` address, and every old `wya.tf/media/...` link keeps working
- Files are cached hard and can be used from any website, so they load fast everywhere
- **api.wya.tf** is a free, read-only public API: `/v1/status`, `/v1/changelog` and `/v1/leaderboard`, plus `/v1/ping` to check it is alive
- No key needed. Answers are cached for a few seconds and limited per visitor, so please be kind
- **status.wya.tf** shows live whether wya.tf, the database, uploads, Discord and the other parts are up
- The status page updates itself while it is open, no reload needed
- **help.wya.tf** is the Help Center on its own address, old links forward there

### Status bot
- A Discord bot keeps **one live status card** in the status channel and edits it every minute, in the same colors and wording as the status page
- When something goes down, the bot posts an alert and pings everyone
- When the service is back, the bot replies to both alerts with a short "fixed" message that pings nobody
- A single failed check is ignored: an alert only comes after two in a row, so no false alarms

### Emails from wya.tf
- wya.tf now sends its own emails from **no-reply@wya.tf**, in the black and blue wya.tf design with the full logo
- Replies land in **contact@wya.tf**, copyright and legal questions go to **legal@wya.tf**
- **Security:** new sign-in on an unknown device, password changed, authenticator app on or off, passkey added or removed, new backup codes
- **Moderation:** suspension, warning, appeal accepted or denied, suspension lifted
- **Account:** welcome mail, verification approved or rejected, address changed, Discord or Yapin’ connected or disconnected, and a goodbye mail when an account is deleted
- Sign-up, recovery and confirmation codes use the same design
- Flood protection: the same mail never goes out twice within 10 minutes, and nobody gets more than 12 mails an hour
- Contact, Help, Copyright and Imprint pages now show the new addresses

### Account
- **Change your email address** in [Settings → Account](https://wya.tf/dashboard/settings#account). Enter your password and the new address, then confirm with a 6-digit code we send to the new one
- Your old address gets a warning mail, your other devices are signed out and the change shows in your security log
- **Download your data**: your account, links, aliases and page settings as one JSON file

### Improvements
- The logo in emails now loads reliably: one picture with the full logo, served from `cdn.wya.tf`
- Email logos stay sharp on high resolution screens
- Sign-in and security mails say which device was used

### Bug fixes
- Fixed the email logo not showing in some mail apps

> Found another bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 1.1.0 Beta | 2026-12-02 | update

> Your visitors can finally talk back. Every page now has a **comment window**, plus likes and dislikes. Turn them on in [Customize → Likes & comments](https://wya.tf/dashboard/customize#feedback).

### Comments
- New comment window in one corner of your page, opens upwards or downwards from the button
- Reply to comments, with **Show / Hide replies** so long threads stay tidy
- Heart a comment to show some love
- Sort by **Newest first**, **Oldest first** or **Most liked**
- Pin one comment to the top of your page
- Edit your own comments after posting
- Badges show next to names, the same ones the person shows on their own page
- Only you and the wya.tf owner can pin comments or delete other people's. Everyone can delete their own
- Only signed-in people can comment, with a limit of 280 characters and a short cooldown against spam
- If your music player sits in the same corner, the comments move to the next free one

### Feedback
- **Like and dislike** buttons in the footer of your page
- Press the same button again to take your vote back
- You can't rate your own page
- Switch likes and comments on or off separately

### Display name
- New **Hide display name** option: only your @handle shows on your page
- Your badges then sit cleanly above the handle

### Improvements
- Comments and reactions stay hidden on private or banned pages
- Comment window is mobile friendly and respects reduced motion

### Bug fixes
- Fixed pinning and deleting comments being possible for team ranks on pages that aren't theirs

> Found another bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 1.0.0 Beta | 2026-12-02 | update

> Tags are now **skills**. Show off your tech stack on your profile with [skills](https://wya.tf/dashboard/customize#badges).

### Skills
- **203 developer skills** with official logos and brand colors, from React and Python to Docker and Unity
- Sorted into 9 categories: Web, Languages, Backend, Data, AI, DevOps, Apps, Game dev & design and Tools
- Search across all categories at once
- Pick up to 10 skills; each one opens its official website
- Missing from the list? Add your own with a custom name and any icon from Iconify

### Improvements
- Skill logos now load reliably, even on servers with a read-only disk
- The skill picker shows its categories as clean sections, like the link picker

### Bug fixes
- Fixed the layout of the music card inside the profile card
- Fixed the scrolling frame on the alias tab when you only have one alias
- Fixed leave and arrival messages being sent twice on Discord
- Fixed custom labels on links not working

> Found another bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 0.9.0 Beta | 2026-12-01 | release

**wya.tf is live.** The first public beta of your free link in bio: one clean page for all your socials at `wya.tf/you`. No plans, no ads, no card.

### Your page
- Claim your own address: `wya.tf/yourname`
- Name, picture, bio and a typewriter line
- Four page layouts
- Backdrop with an image or a short video
- Your own font, mouse cursor and click sound
- Visual effects, cards and sections
- Live updates: changes you save show up on open pages right away
- The Last.fm card is gone: Last.fm moved its API behind Pro, so we had to remove it. Last.fm still works as a normal link.

### Links
- Real brand icons for all the big platforms: Discord, Instagram, X, TikTok, YouTube, Twitch, Spotify, GitHub, Steam, Roblox and more
- Crypto wallets: one click copies the address
- Safe outbound links: visitors get a notice before they leave wya.tf
- Drag and drop to sort your links

### Music
- Background music player with several songs per page
- Lyrics support, play/pause, skip and volume
- Upload your own songs

### Cards
- **Discord:** live status, activity and what you are listening to
- **Last.fm:** now playing and recent tracks
- **Steam:** level, games and hours
- **Valorant:** rank and recent matches
- Spotify, TikTok and Roblox previews

### Accounts and security
- Sign up with email, or log in with Discord or Yapin’
- Two-factor authentication with an authenticator app and backup codes
- Passkeys for passwordless login
- Device overview and password strength check
- Password change and recovery by email

### Community
- **Verified** badge and more badges: Owner, Staff, Developer, Partner, Helper, Contributor, Bug Hunter, Early Supporter and Server Booster
- Server Booster badge and badge roles synced with the Discord server
- Leaderboard of the most viewed pages
- Aliases: extra addresses for one page
- Notifications and a Help Center

### Dashboard
- Overview, analytics for views and link clicks, and a link manager
- Settings for address, visibility, connections, security and account
- QR code for your page
- Bug reports and verification requests

### Under the hood
- Runs on its own domain **wya.tf**
- Uploads are stored safely on Backblaze B2
- Accounts live in Supabase
- Fixed missing icons in the music player
- Automatic update notice for open tabs after a new version goes live

> This is a **beta**. Things can still change or break. Found a bug? Report it in **Settings → Verification & bugs**.
