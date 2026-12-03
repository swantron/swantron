---
id: 1007
title: 'WordPress to Hugo Migration'
date: 2026-01-18T05:00:00+00:00
slug: 'wordpress-to-hugo-migration'
description: 'After decades of WordPress pets, swantron.com is now static on Hugo.'
featured_image: '/uploads/2026/01/cowbot.png'
aliases:
  - '/index.php/2026/01/18/wordpress-to-hugo-migration/'
---

This is the first time in decades I haven't had a WordPress instance live. Lordamercy...

![Deleting WordPress site - final step](/uploads/2026/01/delete-wordpress-site.png)

## WP Trucker Logs

Over two decades, swantron.com hopped through most of the hosting trends. Shared hosting on Siteground. Then VMs and databases.. EC2 and RDS, then GAE and not RDS. Then Dockerized one-click pets, a little on GCP but mostly DigitalOcean.

Every one of those was just a different way of babysitting a server. Now it's Hugo and GitHub Actions, and there's no server to babysit.

## The Database

I had a shower thought about how gross a WordPress database might end up after being left out in the rain for 20 years (2005-2025). I finally checked. My final database dump: 34MB and 555,947 lines of text.

![SQL file size - 555,947 lines](/uploads/2026/01/sql-file-size.png)

* 122,307 references to `bouncerblog.com`.. a domain that died over a decade ago.
* Serialized PHP arrays stored as strings. Want to change a simple rewrite rule? Nope. Good luck parsing a 2,000-character string in `wp_options`.
* Thousands of `_transient` entries and orphaned plugin settings that WordPress autoloads on every single page request, long after the plugins are deleted.

The database had become a dumpster fire. Markdown files are nice. No more regex-searching a SQL dump just to find a setting.

## The Migration

Moving a thousand-plus posts is a special kind of hell. I wanted to strip the ugly legacy `/index.php/` prefix off my URLs without breaking 20 years of external links.

I wrote some dirty Python to fill in Hugo's `aliases` field and map the shitty legacy paths to the new clean ones:

```yaml
title: "This Old Post about Hot Sauce"
slug: "this-old-post-about-hot-sauce"
aliases:
  - /index.php/2005/10/10/this-old-post-about-hot-sauce/
```

![Alias example in frontmatter](/uploads/2026/01/alias-example.png)

Hugo generates redirect pages at the old paths during the build. Every bookmark (yeah right), share, and search result still lands.

## The New Stack

Hugo, with the Paper theme and my own layout overrides on top. GitHub Pages and Actions for hosting. It's free, there's nothing to patch, and the URLs are sane. No comments, because I'm not collecting feedback from blog commentators.

I write Markdown, I `git push`, and it's live.

It feels like the OG blogging days again. We had CMS shit back then, but blogging was largely just writing and publishing. SEO made things weird for a bit (paid posts... did that) and we tried to mash PHP junk onto all sorts of places for no particular reason. The CMS never really got better, and blogs sort of died under their own weight.

In a way, I'm jumping back in with the terminal Gs who never bothered down this path in the first place. They've been over there in their minimal setups, posting random shit about obsolete tech this entire time, while the rest of us were fighting database corruption.

<img src="/uploads/2026/01/cowbot.png" alt="Cowbot - The migration buckaroo" class="cowbot-image" />

Here's to another decade. Cattle, not pets.
