# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.8 - 2027-01-01

### Fixes

- screen-signups: on Next.js, don't let a proxy the app already has pass on an answer that the visitor wrote. If your app has one and you added the check with an earlier version, run the skill again ([`5b23fd7`](https://github.com/internetdata/skills/commit/5b23fd76dd113f0b5493734c1fab26845da0d2b9), [`f193b5c`](https://github.com/internetdata/skills/commit/f193b5cc0731a031bafbd02cee2921e1e40da254))
- screen-signups: on Next.js, cover the home page under a `basePath` and `/_next/image`, and refuse an action that Next sent on from another page ([`5b23fd7`](https://github.com/internetdata/skills/commit/5b23fd76dd113f0b5493734c1fab26845da0d2b9))
- screen-signups: in Django and Rails, check a sign-up at any depth, such as `/de/accounts/signup`, and spend no lookup on a path that only starts that way, such as `/signup-newsletter` ([`5b23fd7`](https://github.com/internetdata/skills/commit/5b23fd76dd113f0b5493734c1fab26845da0d2b9))
- screen-signups: in Django and Rails, refuse a sign-up that no lookup was made for. It was let in with a line in the log ([`f193b5c`](https://github.com/internetdata/skills/commit/f193b5cc0731a031bafbd02cee2921e1e40da254))

## 1.0.7 - 2026-12-31

### Fixes

- screen-signups: on Next.js, say what to change where the form posts to a Route Handler, such as `/api/register`. Following 1.0.6 there turned every sign-up away ([`aa8f40b`](https://github.com/internetdata/skills/commit/aa8f40b2206049e0c1d8f0efaaea50872fabde3e))
- screen-signups: in Django and Rails, check a sign-up under a language's path, such as `/en/signup`, and log an error for one that isn't checked ([`441d5d7`](https://github.com/internetdata/skills/commit/441d5d744c604ac7f0c142b0435c20c2c5033fc0))
- screen-signups: a Rails app on Rack 2 starts again ([`441d5d7`](https://github.com/internetdata/skills/commit/441d5d744c604ac7f0c142b0435c20c2c5033fc0))
- screen-signups: on Next.js, keep a proxy the app already has, and name the VPN and proxy fields as the API does ([`441d5d7`](https://github.com/internetdata/skills/commit/441d5d744c604ac7f0c142b0435c20c2c5033fc0))
- screen-signups: say what to trust behind a load balancer in Express, which other Better Auth sign-ups to add, and how to check a class-based or async view in Django ([`441d5d7`](https://github.com/internetdata/skills/commit/441d5d744c604ac7f0c142b0435c20c2c5033fc0))

## 1.0.6 - 2026-12-31

### Fixes

- screen-signups: on Next.js, check a sign-up on whichever page it is posted to, and don't believe an answer that the visitor wrote. With the form on a second page, such as `/en/signup`, a Tor visitor could get past the check. If you added the check with an earlier version, run the skill again ([`1d3672e`](https://github.com/internetdata/skills/commit/1d3672e0106aa0dd0f9f0dae3f364f799350876a))
- screen-signups: on Next.js, turn away a sign-up that no lookup was made for. A lookup that fails still lets people in ([`f9c850f`](https://github.com/internetdata/skills/commit/f9c850f9a91e95fe46ae83cede9cd896bf26d813))

## 1.0.5 - 2026-12-29

### Fixes

- screen-signups: say which sign-ups Better Auth's plugin checks, and what to add for accounts made through Google or GitHub ([`60832a8`](https://github.com/internetdata/skills/commit/60832a84363b746a84a4b02f2d37964030506405))

## 1.0.4 - 2026-12-26

### Fixes

- screen-signups: let people on iCloud Private Relay, Cloudflare WARP and a company's gateway sign up, and look up the form's `POST` alone in Django and Rails ([`487ed23`](https://github.com/internetdata/skills/commit/487ed23eb211a11f8642f3a4115b83e6f02def0b))

## 1.0.3 - 2026-12-23

### Fixes

- integrate-internetdata: read the packages' pages where they are now ([`04b3a6e`](https://github.com/internetdata/skills/commit/04b3a6e2a0152ba9e82593244936000655522ba6))
- Say Tor node, not Tor exit: the check matches relays too ([`03bcf99`](https://github.com/internetdata/skills/commit/03bcf994ff692e45a481d1cd5ca64dddd186a5bb))

## 1.0.2 - 2026-12-20

### Fixes

- screen-signups: close three ways a sign-up got past the check ([`daa83fe`](https://github.com/internetdata/skills/commit/daa83fe9673359f9ccc00c49ceb498a9751bf2e6))

## 1.0.1 - 2026-12-07

### Fixes

- screen-signups: no quota without a key, and past a free key's the sign-up goes through ([`a436aa7`](https://github.com/internetdata/skills/commit/a436aa7f4290afa01dd55521092c6f71c2ffad45))

## 1.0.0 - 2026-12-07

### Features

- Add integrate-internetdata ([`46c9afa`](https://github.com/internetdata/skills/commit/46c9afa7bccd2e2887a719b2682977f5e5cc25d8))
- Add screen-signups ([`536cb8c`](https://github.com/internetdata/skills/commit/536cb8c859904ac38ca4b92ace0df59d05492813))
