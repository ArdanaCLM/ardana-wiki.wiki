A list with common mistakes that should be avoided when changing the Ardana codebase. This is required when Ardana gets integrated into a distribution like openSUSE or SLES.

***
**Please try to keep this list short, and only add examples that were found in the Ardana codebase**
***


## `systemd` service files

1) Do not install or override `systemd` services files into `/usr/lib/systemd/system/`. These files are owned by packages (e.g. RPM) and might be overwritten from a package update. Use `/etc/systemd/system/` instead.
1) For single/multi line modifications in a service file, there are so called "drop-in directories" (e.g. `/etc/systemd/apache2.service.d/`) where adjustments can be made (see https://www.freedesktop.org/software/systemd/man/systemd.unit.html)

## Templates for system service config files

1) Try hard to avoid copying system configuration files into ansible templates as they get modified with updates from (say) the package maintainer over time, and can get out of sync. Prefer to modify only the one setting that you want to modify, over what is shipped in the package.

## Links in `/usr/bin` or `/usr/sbin`

1) Do not link any scripts/binaries into `/usr/bin/`, `/usr/sbin/`, `/bin/` or `/sbin/`. Theses directories and containing files are owned by packages. Instead use `/usr/local/bin` and `/usr/local/sbin/` if absolutely necessary

## Stuff under `/opt`

The `/opt` space is reserved for ISVs (independent software vendors) and should be avoided by distribution vendors (e.g. SUSE).  Better move it under `/usr/lib` or `/var/lib`.

## Stuff under `/var/www`

On SUSE `/var/www` is relocated to `/srv/www`. While both paths work fine and there isn't a major difference, it should be consolidated under `/srv/www` eventually.

