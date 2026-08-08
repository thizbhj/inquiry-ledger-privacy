# inquiry-ledger-privacy

The public privacy policy for **Inquiry Ledger**, hosted on GitHub Pages so Meta's
App Dashboard has a URL it can reach.

One file, `index.html`, with its CSS inline. No build step, no dependencies, and
nothing that can break between here and a rendered page.

Contact address on the policy: `privacy@jonnicheatwood.com`.

## Publishing it

The repository must be **public**, since GitHub Pages on a private repo needs a
paid plan and Meta must be able to fetch the page anonymously.

```bash
cd ~/Projects/inquiry-ledger-privacy && gh repo create inquiry-ledger-privacy --public --source=. --remote=origin --push
```

Then enable Pages:

```bash
gh api -X POST repos/thizbhj/inquiry-ledger-privacy/pages -f 'source[branch]=main' -f 'source[path]=/'
```

Or through the web interface: **Settings → Pages → Deploy from a branch →
Branch `main`, folder `/ (root)` → Save.**

First publish takes a minute or two.

## The URLs Meta asks for

| Meta field | Value |
|---|---|
| Privacy Policy URL | `https://thizbhj.github.io/inquiry-ledger-privacy/` |
| Data Deletion Instructions URL | `https://thizbhj.github.io/inquiry-ledger-privacy/#data-deletion` |

Meta sometimes asks for the deletion URL separately from the privacy policy. The
`#data-deletion` anchor points at the deletion section of the same page, which
satisfies it without a second page to maintain.

## Keeping it true

This policy describes what the tool actually does today. It records inbound
Instagram messages for one connected account, stores them locally, shares them
with nobody, and sends nothing. Those claims match
`docs/adr/ADR-0002-the-system-never-sends.md` in the Inquiry Ledger repo.

If that ever stops being true (a hosted deployment, a second operator, an
outbound feature, anyone else's account), this page is rewritten **before** the
change ships, not after. A privacy policy that has drifted from the software is
worse than none, because it is a false statement rather than a missing one.
