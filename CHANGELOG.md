# Changelog

## 1.1.1

- The bottom of every dashboard page now shows how to reach me: add **deek** as
  a friend on Discord and send a message request that mentions Noshi (for a bug, attach the
  log file from Setup → Log). It also links to my Twitch channel, to every Noshi release and
  to this version's release notes. The **?** button at the right end of the page tabs shows
  the same help from anywhere. The links are also in README.txt.
- Made with 💙. Looking to tip me? Please give it to your local animal shelter instead. 🐶🐱

## 1.1.0

New looks for name tags, updates from inside Noshi, and no more console window.

- Noshi runs quietly in the tray now, without a black console window. Click its tray icon to
  open the dashboard; right-click it for Open Noshi and Close Noshi. Hover over it to see
  whether Twitch and VTube Studio are connected. If you turned off opening the dashboard on
  start, a notification tells you Noshi is running. If Noshi has to close because of a
  problem, a message box says why.

- Nine new effects: neon, electric, hologram, aurora, gold foil, chrome, frozen ice (with
  icicles), glitch and pop-art comic. Neon, electric, glitch and pop-art use the gifter's
  color; the others have their own.
- Cartoon fire in red, blue and purple: drawn flames with a dark outline that lick upward and
  throw off drops. The original fire is still there and looks the same.
- The effect picker is grouped (Fire, Glow & light, Metal & ice, …) with an Animated
  checkbox, instead of one long list with every effect twice. Your tiers and gifters keep
  their effects.
- The gifter editor tells you when an effect has its own colors, so a name color change
  doesn't seem to do nothing.
- Updates from inside Noshi: when there's a new version, the dashboard says so at the top
  with what's new, and **Update and restart** installs it in a few seconds. Noshi never
  updates or restarts by itself, and keeps quiet about it on the Live page while you're live.
  Updates are checked to really come from Noshi, and if a new version doesn't start, the one
  you had comes back by itself. Turn the checks off under Setup → This dashboard.
  (Coming from 1.0.0, update by hand this once.)
- Fixed: after an update, the dashboard could show old-style previews for up to an hour.
- Sturdier Twitch connection. If Twitch stops accepting your login, Noshi shows a new login
  code instead of retrying forever. Failed connections are retried less and less often, a
  dropped connection is noticed sooner, and a garbled message from Twitch can't stop Noshi.

## 1.0.0

First public release.

- Gift-sub gifters get their name pinned onto your VTube Studio model once they've gifted
  enough subs, in their Twitch chat color. Tags level up through six tiers (solid, gradient,
  red, blue and purple fire, sparkles), animated or still.
- Pin spots you click on your model, per model, and movable by dragging in VTube Studio.
- A queue mode to approve new names first, per-gifter customization, per-model settings and
  configuration backups.
- A dashboard with a Live page that fits an OBS dock, and a guided first-run setup.
- A portable Windows download: extract it and run Noshi.exe, with nothing else to install.
- A log file to send when asking for help (Setup → Log → Download log file), and Quit Noshi
  on the dashboard.
