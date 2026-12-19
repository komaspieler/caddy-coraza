# caddy-coraza

[Caddy](https://caddyserver.com) built with the [Coraza](https://coraza.io) WAF
module, which carries the [OWASP Core Rule Set](https://coreruleset.org), plus
the CRS [Nextcloud rule exclusions plugin](https://github.com/coreruleset/nextcloud-rule-exclusions-plugin)
under `/etc/caddy/crs-plugins`. For linux/amd64 and linux/arm64.

```
ghcr.io/komaspieler/caddy-coraza:<caddy version>-<build commit>@sha256:<digest>
```

## What this repository is

A home for the package, nothing more. It holds no source and builds nothing.

The image is built elsewhere and pushed to a registry that sits behind the very
proxy this image runs. A cluster set up from scratch could not pull its proxy
from there, so every build is also copied here, byte for byte: the digest is
the same in both places, and a deployment pinned by digest can pull from
either.

Pin by digest. Tags are never reused, but nothing stops them from being.
