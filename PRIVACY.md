# StephGate Privacy Policy

Effective November 30, 2026 · [Русская версия](PRIVACY.ru.md)

StephGate was called **IPBar** up to version 1.6. This policy covers both.

**StephGate collects nothing.** It has no account, no analytics, no crash
reporting, no ads and no tracking, and its developer never receives any data
from it. To show your public IP address it has to ask a service on the
internet; this page says which services, when, and what they receive.

## When StephGate goes online

When you open its menu, press Refresh or Try Again, click the latency card,
pick another latency host or show the latency row again.

Or when one of its actions runs in Shortcuts, Spotlight or Siri: Get Public IP
Address and Get Country make one lookup, Check for Leaks runs the leak check,
and Is VPN On asks nothing. The desktop widget and the Control Center control
ask nothing either: they show what StephGate last found.

**Watch in Background** is off unless you turn it on in Settings. While it
is on, StephGate also looks up your address when your network changes — a new
Wi-Fi network, a VPN connecting or disconnecting — and when your Mac wakes
from sleep. These lookups go to the same services as below, and do not
measure latency. It also asks ipify for your address once a minute, or your own
lookup service if you set one, to notice a change that raises no network event;
only when the address has changed does a full lookup follow. With it off,
nothing runs while the menu is closed.

**Leaks Are Found** (Settings → Alerts) is off unless you turn it on. With it on,
Watch in Background on and a VPN up, StephGate runs Check for Leaks by itself after
the network changes (at most every five minutes) and every six hours, so the
services it asks, below, receive those requests then too. It never runs with
your own lookup service set.

## Who receives what

| Service | When | What it receives |
| --- | --- | --- |
| [ipwho.is](https://ipwho.is), run by [ipwhois.io](https://ipwhois.io) | Every lookup | Your public IP address. It answers with the location and internet provider of that address. |
| [ipapi.co](https://ipapi.co) | When ipwho.is does not answer, and when you run Check for Leaks | The same. |
| [Cloudflare](https://www.cloudflare.com) (`www.cloudflare.com/cdn-cgi/trace`) | When neither ipwho.is nor ipapi.co answers, and when you run Check for Leaks | Your public IP address. It answers with that address and its country only. |
| [ipify](https://www.ipify.org) (`api4.ipify.org`, `api6.ipify.org`) | When your Mac has a public IPv6 address, and once a minute while Watch in Background is on | Your public IPv4 address, and your public IPv6 address when there is one. |
| A lookup service you set yourself (… → Lookup Service) | Every lookup, instead of all four above | Your public IP address. With one set, ipwho.is, ipapi.co, Cloudflare and ipify are not asked at all. |
| Akamai (`whoami.akamai.net`), and ipwho.is or ipapi.co | Only with a VPN up, Watch in Background on and the DNS alert switched on, when the network changes; never with your own lookup service set | One DNS lookup, which Akamai answers with your DNS server's address. That address goes to ipwho.is, or ipapi.co if it does not answer, once, to learn its country. |
| Your Mac's DNS resolver, and the name servers of whoever runs your public address | After a lookup finds an address that is new this session | One reverse DNS query, which carries your public IP address, to learn the address's name (shown under the provider). No third-party lookup service is involved. |
| [GitHub](https://github.com) (`api.github.com`) | Only in versions downloaded from GitHub (IPBar up to 1.6): when you open the menu, at most once a day; never while it stays closed. The version from the Mac App Store never asks, since the App Store updates it | A request for the latest StephGate release, which carries nothing about you or your Mac. Like every connection, it shows your public IP address. |
| [bash.ws](https://bash.ws) | When Check for Leaks runs: when you run it, or when Leaks Are Found does | Your public IP address, and the addresses of the DNS servers your Mac uses: they look up ten one-off names under bash.ws, which is how the test sees them. |
| STUN servers: stun.cloudflare.com, and stun.l.google.com if it does not answer | When Check for Leaks runs | A few UDP packets carrying no data about you; like every connection, they show your public IP address. |
| Sites you list yourself (Settings → Networks → Sites to Check); none unless you add them | When Check for Leaks runs | One request to the site's `/cdn-cgi/trace` page, which tells it nothing about you; like every connection, it shows your public IP address. |
| The latency host: apple.com unless you choose Cloudflare (1.1.1.1), Google (8.8.8.8) or a host you type | While the latency row is shown | Up to three connections that are opened and closed without sending any data, to time the round trip. |

Every service you connect to sees your public IP address — that is how the
internet works, and it is also the one thing StephGate needs from them. Requests
use HTTPS. Besides the standard details every request carries, such as the
app's name and version and the macOS version, StephGate sends nothing about you:
no identifier, no cookie, nothing stored from an earlier request. The names of
these services and of the latency host are looked up by your Mac's DNS
resolver, as for any connection.

These services have their own privacy policies:
[ipwhois.io](https://ipwhois.io/privacy),
[ipapi.co](https://ipapi.co/privacy/),
[ipify](https://www.ipify.org) (which states that it logs no visitor
information), [bash.ws](https://bash.ws),
[GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement), [Apple](https://www.apple.com/legal/privacy/),
[Cloudflare](https://www.cloudflare.com/privacypolicy/) and
[Google](https://policies.google.com/privacy).

To stop the latency connections, hide the row: … → Show → Latency.

## What stays on your Mac

- **Your local network address** and the name of the interface are read from
  macOS and never sent anywhere.
- **Settings** — which rows are shown, the latency host, and whether the
  welcome window has been shown — are kept in the app's own preferences.
- **Countries, addresses and networks you allow**, the sites you list (both in
  Settings → Networks), and the time a pause of alerts ends, are kept in the app's preferences and never sent
  anywhere.
- **Networks you require a VPN on, or want no alerts on,** are remembered by their router's hardware
  address, in the app's preferences, and never sent anywhere.
- **The last address found**, with its country and place, is kept in an app
  group shared with StephGate's own widget, so the widget can show it.
- **Launch at Login** is registered with macOS only when you turn it on.
- **The clipboard** receives an address when you click to copy one. StephGate never
  reads the clipboard.
- **Addresses seen this session** are kept in memory to show the Earlier
  list, and are gone when StephGate quits.
- **History**, only if you turn on Keep History on This Mac (Settings →
  General; off by default): every new public address with its time, country,
  place and provider, and the start and end of every VPN drop while Watch in
  Background is on. It is a file in the app's container, entries older than 90
  days are deleted, and it is never sent anywhere. Clear History deletes it;
  Export as CSV writes a copy only where you choose. With it off, nothing from
  the network is saved to disk.

To remove everything StephGate keeps, quit it and move it to the Trash, then
delete `~/Library/Containers/com.andreipalonski.stephgate` (and
`~/Library/Containers/com.andreipalonski.ipbar` for a version called IPBar).

## Report a Problem

… → Report a Problem opens a new issue on GitHub in your browser, filled in with
StephGate's version, the macOS version, the interface language, a few settings and
the last error, with IP and hardware addresses hidden. StephGate sends nothing
itself: you read the issue and decide whether to submit it, and GitHub's
privacy statement then applies.

## Downloads

From version 2.0 StephGate is downloaded from the Mac App Store, which is
covered by [Apple's privacy policy](https://www.apple.com/legal/privacy/).
Downloading earlier versions, called IPBar, from GitHub is covered by
[GitHub's privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## Changes

This policy lives in a public repository, so its history shows every change.
If StephGate ever starts to send anything new, this page changes before the app
does.

## Questions

Open an issue at [github.com/skerjie/ipbar-site/issues](https://github.com/skerjie/ipbar-site/issues).
There is nothing to ask the developer to delete: none of your data reaches
them.
