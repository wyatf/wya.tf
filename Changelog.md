# Changelog

## 1.1.0 Beta | 2026-12-02 | update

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

## 1.0.0 Beta | 2026-12-01 | release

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
