# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills) InternetData Skills

[![license](https://img.shields.io/github/license/internetdata/skills)](LICENSE)

The official [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills) skills for coding agents: Claude Code, Codex, Cursor, Gemini CLI and the rest that read [Agent Skills](https://agentskills.io).

## Getting Started

```console
npx skills add internetdata/skills
```

The [skills](https://skills.sh) CLI asks which agents to install them into, and copies each skill into that agent's skills folder. The skills are plain Markdown and run nothing themselves.

## What's in it

- `integrate-internetdata`: adds InternetData to any app end to end, following our instructions for coding agents: the official middleware or SDK for its stack, the key read from the environment, the lookup where the app uses a visitor's country or network, and a test with two known addresses.
- `screen-signups`: adds a sign-up check to a Next.js, Express, Better Auth, Django, Laravel or Rails app, refusing accounts from Tor nodes (and from hosting networks, VPNs and residential proxies, with a paid key) through our official libraries, and from the countries you name. People on iCloud Private Relay, Cloudflare WARP or a company's gateway still get in. It fails open, so an outage of ours never stops a sign-up.

## What it sends

Nothing, until your agent writes code that calls the InternetData API, and your app then sends that API the addresses it checks, with the key you give it. Our privacy policy is at [internetdata.io/privacy](https://internetdata.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=skills), and questions go to support@internetdata.io.

## Other Libraries

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills)

## License

This project is licensed under the [MIT License](LICENSE).
