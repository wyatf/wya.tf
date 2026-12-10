# Changelog

## 3.0.0 | 2026-12-10 | new

wya.tf 3.0 is a new look and a lot of rebuilt pages. Black and white with liquid glass, a new navigation and a more spacious editor.

### New look

- A black-and-white design with liquid glass surfaces. The old blue is gone, and so are the coloured tiles behind icons.
- The Dashboard, Help Center and legal pages have the white starry sky.
- New logos everywhere, including the favicon and the emails. The logo wears its winter hat again.
- The winter event keeps its colours: advent calendar, lights, frost effects and frames.
- Less blur and lighter animations, so pages run smoother. Profiles with a video or GIF background went from about 51 to 60 fps in our test.

### Dashboard

- All Dashboard pages are redesigned.
- The side bar made room for a new navigation at the top. On phones it stays at the bottom.
- **Overview:** new cards **Reactions and comments** (likes, dislikes and your newest comments) and **On your page** (links, widgets, sections, skills and songs).
- **Preview** opens in its own large window. There is no preview next to the editor any more.
- The changelog button sits next to the logo, and its card no longer covers the navigation.
- The **Unsaved changes** bar is new. It names the areas you changed and offers Preview, Discard and Save.

### Customize

Every tab is rearranged. Cards sit side by side on wide screens and stack on phones.

- **Identity:** You, Avatar frame, Status and mood, Local time.
- **Content:** Profile widgets next to Sections. Section blocks can be opened and closed one by one.
- **Layout:** Layout, Material, Links, Footer line, Likes and comments.
- **Background:** Background, Effects, Accent and Text.
- **Effects:** Name effect, Behaviour, Cover screen, Cursor, Click sound and Pointer effect.
- **Badges and skills:** a clearer Skills card, Badges and Verification. Verified users see their badge and the date since when they are verified.
- **Browser and sharing:** Favicon, Tab title with a live browser tab preview, and Link embed.
- Long cards have collapsible parts.
- **Gallery:** compact tiles and no limit on the number of images. Up to 5 MB per file and 50 MB of storage per account.
- You can upload many more images per hour than before.

### Public profiles

- Your chosen layouts and settings stay exactly as they were.
- Very tall sections are no longer cut off.
- Many badges, many skills, long names and long statuses wrap cleanly.
- Grid galleries with more than six images use three columns on wider screens.

### Settings

- Rebuilt with your address card on top and four tabs: **General**, **Connections**, **Security** and **Account**.
- Old direct links like `#security` and `#account` still open the right tab.

### Notifications

- Four status cards on top, your history (Today, Yesterday, Earlier) with filters, and the settings beside it. On small screens they stack.

### Aliases

- Rebuilt: create aliases and see your numbers on top, then search and filters, a list with the mode, visibility and actions of each alias, and a short explanation at the bottom.

### Analytics

- New design. Counting is unchanged.
- New cards: **Countries**, **Time of day** (hours in UTC) and **Weekdays**.
- Weekdays now shows the average over the period you picked, not only the last 7 days.

### Promo codes

- The promo page is completely new, with a redeem card, how it works, the rewards and common questions. Redeeming works as before.

### Shop

- **shop.wya.tf** is coming soon. There are no products or prices yet.

### Help Center and legal

- Help articles match the new navigation and the new preview window. The API articles describe the public API.
- The horizontal overflow on phones is fixed.
- The legal texts are updated.

### Winter event

- The event ends on **1 January 2027 at 00:00** (Europe/Berlin). After that nothing can be claimed any more.
- Badges and rewards you already got stay.

### Discord bot

- New cards without colour stripes and without emoji headings. The status dots stay.

### Removed

- The **Developer Portal** is gone: API keys, **Log in with wya.tf**, webhooks and `/v1/me` no longer work. Programs that use them will stop working.
- The read-only public API stays. Signing in with Discord and Yapin’ is not affected.

### Fixes

- The bars and staggered animations on the leaderboard and the changelog were blocked by the browser. They work again.
- **Scroll for more** no longer sits in a box.
- Dialogs now dim the page instead of blurring it, and the snow pauses while a dialog is open.

Found a bug? [Report it here](https://wya.tf/dashboard/bugreport)
