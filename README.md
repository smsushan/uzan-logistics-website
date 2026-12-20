# Uzan Logistics – Coming Soon

Launch page for [Uzan Logistics](https://uzanlogistics.com), a freight company covering ocean freight, road haulage and port handling. The full site opens on 1 March 2027; until then this page runs a live countdown to launch and gives visitors a way to get in touch.

Live: https://uzanlogistics.com

![Closed container doors with the launch countdown](screenshots/desktop.png)

Visitors land on a shipping container with its doors shut. Breaking the seal swings the doors open and shows the launch page inside.

![Launch page after the doors open](screenshots/desktop-open.jpg)

On a phone the container stretches to fit the screen:

<img src="screenshots/mobile.png" alt="Mobile view of the container doors" width="300">

## What's on the page

- Container door intro with a "break the seal" button
- Countdown to the launch date
- Contact line with phone and email
- Visitor counter
- Open Graph and Twitter card tags so links look right when shared
- Responsive layout down to small phones

## Stack

Plain HTML, CSS and JavaScript in a single file. No build step and no framework, so it loads fast and can be hosted anywhere that serves static files.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: markup, styles and script |
| `favicon.ico` | Browser tab icon (16 and 32 px) |
| `apple-touch-icon.png` | Home screen icon for iOS (180 px) |
| `og-image.jpg` | Preview image for social shares (1200 × 630) |
| `screenshots/` | Images used in this README, not needed on the server |

## Deploy

Upload the four site files to the web root (`public_html` on cPanel). Nothing else is needed.

## Credits

Built by Md Sifat Musfiq Sushan for Uzan Logistics.
Powered by [AVENX BD](https://avenx.bd).
