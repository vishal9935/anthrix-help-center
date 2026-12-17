# Anthrix Help Center

Public documentation for Anthrix, hosted with Mintlify.

The site source is Markdown and MDX. Product behaviour described here is taken from the current Anthrix application. Do not document a workflow that the product does not ship.

The intended public address is `https://help.anthrixai.com`. Until that domain is verified, the site is served from its Mintlify subdomain.

## Local check

Requires Node.js 22.20 or newer, and not Node.js 25.

```bash
mint validate
mint broken-links
mint dev --no-open
```

## Publish

Push the production branch of this repository. Mintlify builds from that branch. Stay on the Mintlify Free plan unless a paid upgrade is explicitly approved.
