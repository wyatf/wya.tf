# Changelog

## 2.5.0 | 2026-12-08 | update

### New badges

Five new badges, and a few of them hand themselves out.

**Tester** · Epic
Handed out by the owner to people who test wya.tf before everyone else. Pick your favourite colour under Dashboard → Customize → Badges: purple, orange, white, blue or pink.

**Rare Username** · Legendary
Automatic for every username with only 1 to 4 characters. It follows your username when you change it. Aliases don’t count.

**Mythic Username** · Unbelievable
Automatic when your username or any of your aliases contains an emoji.

**Username Collector** · Unbelievable
Automatic once you have made 20 or more aliases yourself. Aliases given to you by the team don’t count.

The automatic badges appear the moment you qualify and go away again if you no longer do.

### Reserved usernames

- The list of reserved names moved from `/giveaways` to **help.wya.tf/rusers**. Old links still work.
- The page has a new, calmer glass design.
- When you type a reserved name on the homepage, you now see a red, underlined **Reserved**. Click it to open the list.
- `github` is now reserved.

### Fixes and improvements

- **Minecraft card:** the country flag is shown once, the preview now follows the picture you choose, and the 3D head is rendered from the player’s real skin.
- **Steam card:** fixed a bug that made the Steam card fail to load.
- **Comments:** the like and reply buttons now sit cleanly under the comment text.
- **Links:** blocked domains are now also blocked in links on your page, not only in email addresses.
- **Instant delivery:** notifications, bans, unbans and warnings now reach you right away without reloading the page.
- **Emoji addresses:** addresses with emoji or special characters now show as written (for example `wya.tf/💸`), and copying the link copies that same address.
- **Aliases:** aliases given to you by the team are now marked **Given by the team** in your alias list.

## 2.4.0 | 2026-12-08 | update

> Apple emojis everywhere, editable skills, a playable song on the home page and a smoother winter event.

### Apple emojis
Emojis now look the same on every device. Profiles, bios, cards and the dashboard all show the Apple style, whether you're on Windows, Android or Linux.

### Home page
The Features page is gone. Its highlights now live right on the home page, in three live previews you can try without signing up:
- **Interactive sound**: a playable demo song with a real player, synced lyrics, seek bar and volume control.
- **Live Discord presence**: your real status and activity, straight from Discord.
- **Link safety**: the heads-up visitors see before a link leaves wya.tf.

![New features](/assets/new-features.png)

### Profile widgets
The home page now shows real, live widget cards for Discord, Spotify, Twitch, Chess.com, Minecraft and more.
- The Minecraft card now shows a real **3D head**, and the preview in the editor updates instantly when you switch between 3D head, 3D skin and headshot.
- Fixed the country flag showing up several times on a card.

![Profile widget preview](/assets/profile-widget-preview.png)

### Skills
- You can now **edit your skills** after adding them, no more deleting and re-adding.
- Around 200 new brand and tech icons to pick from.
- New player look: **Auto** picks the best style for your profile, and **Outline** gives the player a clean outlined look.

### Layouts
- The **Minimal** layout now uses the **Bare** material, so your profile sits directly on the background without the glass box.
- **Auto** sizing keeps media at its real proportions (1:1 stays square).

### Uploads
- The **upload file limit is gone**. Add as many files as you need.
- GIF and video backgrounds load and play more smoothly.
- Fixed uploads getting stuck on "Finish your current upload first".
- Fixed adding a Spotify track list getting stuck.

### Compare and leaderboard
- The comparison page now shows pricing for competitors only where it's clearly stated.
- The leaderboard now ranks **All time** only.

### Winter event
`/winterevent` now fits on one screen.

### Smaller fixes
- Shorter, clearer error messages when picking a username.

> Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 2.3.0 | 2026-12-07 | update

> **Faster, clearer and more Christmas.** Smoother profiles and home page, new Features, Compare and Leaderboard pages, a Badge guide, new rules for verification and a card for banned accounts.

### Speed
- Profiles with a **video background** are much smoother, especially with blur. The video is now drawn small and stretched, so the browser no longer has to blur every frame at full size
- Glass cards, the footer and the home page no longer redo their blur on every frame. They look the same but run noticeably lighter
- Snowfall and profile effects (like the aurora) use less power, and the cursor effect is lighter too
- The **click-to-enter** screen opens smoothly. Page, video and music start after the first frames of the animation

### Christmas Event
- Every door of the **advent calendar** now has its own winter design: frost, ember, pine, aurora, night, berry and gold for the finale. Some doors are wider
- An animated **Santa hat** sits on every logo while the winter theme is on
- Once you claimed your Christmas 2026 badge, its card on the event page disappears

### Badges
- New help page **help.wya.tf/badges**: how badges work, how to get them and every built-in badge in display order, sorted by rarity
- New automatic badge **Badge Collector**: you get it when you own 5 or more other badges
- Helpers no longer count as team on the Team page. They have their own "Helpers" card

### Verification
- The rules are now clearer and listed on [help.wya.tf/verified](https://help.wya.tf/verified) and in the form: **1,000 followers** on one platform (Twitch and Kick count now), an account at least **7 days old**, a public page, a line in your bio, a screenshot, no active ban, and a **14-day wait** after a declined request

### Banned accounts
- The public page of a banned account now shows a simple card: picture, @username, shown badges, views and "Banned". No bio, links, comments or reason
- **A permanent ban that is not lifted deletes the account after 30 days.** A lifted ban or an accepted appeal deletes nothing. Timed bans never delete an account. You are told about the deletion date on your suspended page, by notification and by mail

### New pages
- **Features** ([help.wya.tf/features](https://help.wya.tf/features)): a new layout with a mock profile, numbers, three chapters and "Five habits of a page that works", each with sources
- **Compare** ([help.wya.tf/compare](https://help.wya.tf/compare)): price cards, "Which one fits you?", a feature table by Price, Look, Content and Data, and details with sources and a check date for every service. Linktree prices are updated to $8, $15 and $35
- **Leaderboard** ([wya.tf/leaderboard](https://wya.tf/leaderboard)): a header with the top score, the number of pages and your own rank, one bar for "Rank by" and "Period", and score bars relative to #1

### Dashboard
- Unsaved Customize changes now **follow you around the dashboard**. A bar lets you review, save or discard them from any page

### Status
- The status page checks every service **every 12 minutes**. The Discord live card shows the same checks

### Bug fixes
- Fixed the status badge (online, idle, do not disturb) on your **Discord card** dropping below the avatar
- Fixed the two small dots of the **mood bubble** lying on top of the picture. They now lead to it, for circle, rounded and square pictures
- Fixed several smaller things in the admin and helper panels

> Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)

## 2.2.0 | 2026-12-06 | update

> **A new dashboard.** A collapsible sidebar, a search with Ctrl/Cmd + K, a mobile dock, rebuilt pages everywhere and a calmer Discord status card. Plus new legal pages, a **Donate** page with the Mythic Donator badge and new Bug Hunter colours.

### New dashboard frame
- The **sidebar** can be collapsed to a slim icon bar with the arrow at the top. wya.tf remembers your choice, and the page no longer flashes when it loads
- **Search and commands:** press **Ctrl/Cmd + K** to jump to a page, switch the theme, collapse the sidebar, open the changelog, restart the tour or open one of your own links
- The **account menu** (bottom left) lets you switch between up to **3 accounts**, change the **theme** between dark and light, repeat the tour and sign out
- **On your phone** the sidebar becomes a drawer and a dock at the bottom gives you Overview, Links, Customize, Analytics and More
- On a normal screen every page now fits **exactly into one window**. Cards scroll inside themselves instead of the whole page

### Pages
- **Overview:** page views for 7 or 30 days, today, best day, clicks and click rate, a setup checklist, tabs for top links, sources and countries, shortcuts, and buttons to copy your link or show its QR code
- **Links:** tap a platform to add it fast, search your list, filter by All, On or Hidden, drag to sort, and switch between your main profile and your aliases
- **Analytics:** 7, 14 or 30 days, as a trend or daily values, with sources, links, weekdays and clicks per view
- **Customize:** three columns with sections, panel and a live preview, plus search, undo and redo and a save bar
- **Settings:** a list of sections on the left that you can collapse. Security is now laid out in two columns
- **Notifications:** tabs, groups for "New" and "Earlier", a "Right now" card for account, verification, warnings and security, and the preferences. The link `#preferences` jumps straight to them
- **Verification and Bug report:** the form and your requests sit side by side, and your new request is highlighted after you send it

### Legal pages
- Terms, Privacy and the other legal texts share one frame: a numbered **table of contents** that marks where you are, a **reading progress** bar, **related pages** and a print view. Old links to sections keep working
- The **Privacy Policy** is much more detailed. It now explains account and security data, sign-in sessions, comments, notifications, reports and bans, promo codes and events, the Developer Portal, our Discord server and bot, and technical logs
- New sections in the **Terms**: "Comments and reactions" and "Developer portal, API and connected apps"
- Last updated: December 6, 2026

### Donate
- New page [wya.tf/donate](https://wya.tf/donate), linked in the footer
- Support wya.tf with **SOL, ETH, USDC, USDT or BTC**. Send your payment, paste the transaction hash on the page, and we check it on the chain
- Every payment can only be claimed once
- Donors get the mythic **Donator** badge right away

### Badges
- The **Bug Hunter** badge now comes in four colours: red, blue, purple and green

### Discord status card
- The status bot in our Discord server was rebuilt. It shows one live card, opens one report per outage and answers with a single "Fixed" message when everything runs again
- If a service drops out again soon after, the same report is reopened instead of a new one

### Bug fixes
- Fixed rows in **Settings → Aliases** being wider than their card on a phone, and menus that opened off screen or under the dock
- Fixed a bar on the Overview, a bar on promo codes and the tour progress bar that did not show up
- Fixed the **Account suspended** page cutting off appeals
- Fixed the sideways scroll on the admin pages on small screens
- Fixed a case where choosing "Admin panel" in the owner menu could show the wrong content

> Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)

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
