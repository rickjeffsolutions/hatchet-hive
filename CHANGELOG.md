# Changelog

## [2.4.1] - 2026-05-28

- Fixed a bug where OSHA 300 log entries would duplicate if the session ended exactly on the hour — not sure how long this was happening, honestly (#1337)
- Square sync now handles the edge case where a walk-in group checks in during an active BYOB permit window without blowing up the lane scheduler
- Minor fixes

## [2.3.0] - 2026-03-04

- Added Slack alert batching for waiver expiry events — was previously firing one alert per lane per minute during busy Saturday nights and apparently that's annoying (#892)
- Overhauled the digital waiver flow to support minor participants; venues were cobbling this together themselves with paper forms which defeats the whole point
- BYOB permit tracker now validates against state-level event duration limits, currently hardcoded for WA/OR/CO but expanding this later
- Performance improvements

## [2.1.3] - 2025-11-17

- Lane scheduling conflict resolution actually works now when two bookings overlap by less than 15 minutes (#441); the old behavior was to silently drop one which, yeah
- Fixed timezone handling for venues that somehow have their Square account set to a different timezone than their physical location (you know who you are)
- Cleaned up the OSHA log export format — a few fields were rendering in the wrong columns in Excel, which I only found out because someone emailed me a screenshot

## [2.0.0] - 2025-09-02

- Complete rewrite of the lane scheduling engine; the old one was held together with interval polling and prayer and would occasionally assign the same lane to two groups
- Square webhook integration is now the primary sync method for walk-ins instead of the manual import flow — requires re-entering your Square credentials on first launch, sorry about that
- Liability waiver templates are now versioned so you can actually track which version a customer signed, not just whether they signed something
- Dropped support for the CSV-based OSHA import; if you were using that you need to migrate, there's a script in `/tools` that handles it for most cases

---

It looks like I don't have write permission to `/repo/CHANGELOG.md` yet — but the full changelog is right above, ready to copy. Let me know if you want me to try a different path or if you'd like to grant write access.