---
id: 1008
title: 'Self-Hosting a Bluesky PDS'
date: 2026-01-29T20:15:00+00:00
slug: 'self-hosting-bluesky-pds'
featured_image: '/uploads/2026/01/jswan-dev-atprotocol.png'
aliases:
  - '/index.php/2026/01/29/self-hosting-bluesky-pds/'
---

I've been sitting on a Bluesky Personal Data Server (PDS) for a few months now. A few of my privacy-nerd friends were asking if anyone had tried to set one up, and I like setting stuff up, so I did. Finally getting around to documenting the thing.

## Why Bother

On Twitter or Facebook your data lives on their servers. The AT Protocol lets you run your own server instead.. your posts, follows, and media live there, and you can move without losing your identity. Basically how email works. Gmail or your own mail server, you can still email anyone.

Bluesky started sidling away from their open stance a bit, my friends got nervous, so here we are.

## My Setup

I set up a PDS at `jswan.dev` on a $6 DigitalOcean droplet. The official Bluesky installer handles most of it.. Docker, Caddy for TLS, gets everything running. The main work was DNS (an A record for the root, a wildcard for subdomains) and clicking through the installer prompts.

![](/uploads/2026/01/jswan-dev-atprotocol.png)

Once it was up, I created an account: `@com.jswan.dev`. Handle format is `username.yourdomain.com`.

![](/uploads/2026/01/bsky-handle.png)

There wasn't a decent start-to-finish guide when I did this, so I wrote one: [bluesky-pds-guide](https://github.com/swantron/bluesky-pds-guide). Domain, droplet, DNS on a few different registrars, email, upkeep. Writing it forced me to make the process reproducible. Hopefully it saves somebody some debug time.

All in, it's around $100 a year: the domain, the droplet, and email I was already paying for.

## I Don't Really Use It

I've set up this whole infrastructure, and I'm not really posting on social media. Not my thing.

That's fine. The point was learning how federated protocols work and having the infrastructure if I want it. If friends want accounts, I can give them invites. The data lives on my server, even if that data is currently just me posting a sweet link to a swantron blog post once every three months.

*Update, Nov 25: moved it off DigitalOcean to a free-tier Google Cloud VM. Same handle, same data, cheaper.*
