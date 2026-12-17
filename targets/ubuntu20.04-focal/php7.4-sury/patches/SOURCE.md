# Patch provenance

No additional patches. The source is Ondřej Surý's complete
`php7.4 1:7.4.33-43+debsuryorg12.1+1` package (packages.sury.org), whose
`debian/patches/0163-Avoid-state-corruption-via-bailout.patch` fixes CVE-2026-109618 and CVE-2026-109619.
Since `7.4.33-36` it also has the security fixes Sury backported from PHP 8.2.36, such as CVE-2026-129538 and CVE-2026-129496 (see `debian/changelog`).
Since `7.4.33-43` it also has the 13 security fixes Sury backported from PHP 8.2.37, such as CVE-2026-151113 and CVE-2026-128988.
The `.dsc` SHA256 is pinned in `target.conf`.

Changes:

- the secure-DNS telemetry patch `0127` and its follow-up `0194` are dropped from the series,
- shipped alongside: `php-common` rebuilt from Sury's `php-defaults` 108+debsuryorg12.1+1
  (`.dsc` SHA256 pinned in `build/build.conf`) without the `Breaks` field of `php-common`:
  it lists older PECL extension packages (`php-apcu (<< 5.1.24-1~)`, `php-imagick
  (<< 3.7.0-12~)`, …) that do not work with PHP 8, and would make apt remove working
  extensions here. The packages need `php-common (>= 2:103~)`,
  and focal has 2:75. Everything else comes from focal itself.
