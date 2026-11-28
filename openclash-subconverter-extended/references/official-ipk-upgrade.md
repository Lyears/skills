# Official IPK upgrades with configuration preservation

## Tested upgrade and asset verification

On 2026-10-21, a Kwrt x86_64 router using opkg was upgraded from the local `1.9.7-r0kwrt1` repack to the official `1.10.4-r0` IPK. The installed converter, OpenClash configuration, local default template, and existing Provider collections were retained. This is a tested case; inspect package scripts and firmware dependencies again for a different release.

The [v1.10.4 release](https://github.com/Aethersailor/SubConverter-Extended/releases/tag/v1.10.4) supplies `SubConverter-Extended-v1.10.4-openwrt-x86_64.ipk` and `SHA256SUMS`. Its verified SHA-256 is `c0e481373ae0c4d1168846804ebb603f35f6beb998d79394e8c6fceb4c6af84d`, applicable only to that asset. Match `opkg print-architecture` before downloading. Verify the complete file against the upstream checksum; an interrupted download must not be installed. A resumed download or downloading directly on the router is sufficient when the original transfer fails and the final checksum matches.

## Capture configuration before installing

Create a private, uniquely named backup directory on the router. Archive the existing paths needed for this installation:

- `/etc/config/subconverter-extended` and `/etc/subconverter/`, including `pref.toml` and any local `Custom_Clash.ini`;
- `/etc/config/openclash`, the active subscription configuration, and existing Provider files;
- any relevant local OpenClash controller patch.

Save checksums of these configuration files, the installed package status, the converter's listener and autostart state, and the running Mihomo Provider names/counts. Keep real subscription URLs, API credentials, Provider snapshots, and backup archives out of the public skill repository. Record the archive's relative paths so restoration targets only the intended configuration.

## Check dependencies before using an exception

Inspect the official IPK's control metadata and maintainer scripts, then run `opkg --noaction install /tmp/<verified-package>.ipk`. Read the diagnostic output: on the tested firmware, this dry run returned exit code 0 while reporting an unsatisfied dependency. Check the resulting installed version and runtime separately after a real installation as well.

The v1.10.4 package declares `luci-base`, `luci-i18n-base-zh-cn`, `curl`, `jsonfilter`, and `ca-bundle`. In this Kwrt case, **only** `luci-i18n-base-zh-cn` was missing from opkg's package records. The Chinese translation was already installed as part of `luci-base`, confirmed by:

```sh
opkg search /usr/lib/lua/luci/i18n/base.zh-cn.lmo
```

The command reported `luci-base` as the owner, and the other dependencies were installed. With those facts established, the unchanged official IPK was installed using `opkg --force-depends install /tmp/<verified-package>.ipk`. This flag bypasses all dependency checks, so use it only when the sole missing dependency is this independently verified, already bundled translation. Install genuinely missing runtime dependencies normally; do not apply this workaround to missing libraries, utilities, or an unexamined set of dependencies. The original dependency declaration remains in opkg's database, so later package operations can still report the translation-package warning.

## Restore settings that package defaults replace

Do not assume that preserving `pref.toml` preserves the full service configuration. In the tested upgrade, opkg replaced the old UCI file with new package defaults because its previous contents had not been modified since installation. The converter then listened on `0.0.0.0:25500`, although `pref.toml` and the local template were unchanged. UCI listener values override preferences through the service environment.

After installation, immediately compare the saved configuration checksums and inspect `netstat -ltn` for port 25500. If the previous UCI settings were replaced, stop the converter, restore **only** `/etc/config/subconverter-extended` from the archive, and start it again. For an archive created relative to `/`, the tested restoration was:

```sh
/etc/init.d/subconverter-extended stop
tar -xzf "$backup_dir/configuration.tar.gz" -C / etc/config/subconverter-extended
/etc/init.d/subconverter-extended start
```

Restore the recorded autostart state as appropriate. The old UCI configuration worked unchanged with v1.10.4, including the `127.0.0.1` listener and disabled automatic updater. Recheck required migration fields for other versions. Restore configuration selectively rather than overwriting upgraded binaries or the entire installation.

## Verify conversion and the existing OpenClash runtime

Completion requires all of the following:

- opkg reports the expected installed version and the converter is running with its intended autostart state;
- `/healthz` returns `ok`, the listener is still `127.0.0.1:25500`, and saved configuration checksums match;
- a normal `target=clash&list=false` request returns HTTP 200 and valid YAML containing the expected Providers, groups, and rules;
- OpenClash is running with its original active configuration and each existing Provider remains nonempty.

For a conversion test, read source addresses from the matching OpenClash UCI `config_subscribe` section and write the result to a private temporary file. A file under `/etc/openclash/config/` can be encoded subscription text rather than a YAML mapping; the generated runtime file and UCI subscription settings are better sources when that occurs. Do not print URLs while extracting them. A test need not activate its output or restart OpenClash. The v1.10.4 case returned two Providers, 35 groups, and 46 rules, and both running Provider node counts remained unchanged; those counts are case observations, not template requirements.

`GET /version` returns an HTML page in v1.10.4. For a concise version check, inspect the `Server` header with `curl -fsSI http://127.0.0.1:25500/version` or read package/build metadata rather than dumping the page.

Keep the upgrade backup through these checks. When the user authorizes cleanup after a successful upgrade, delete only that upgrade's named backup directory and verify it is absent. Remove temporary subscription inputs, test output, downloaded packages, and temporary SSH helpers as applicable. Do not delete older or unrelated backups as part of this cleanup.

## Upgrade OpenClash alongside the converter

Use the official release that matches the router's package manager. Install and verify each package separately to keep failures isolated. Read the IPK control files, especially `preinst`, `postinst`, and `postrm`. Some OpenClash packages stage configuration in fixed `/tmp` paths and delete service directories during removal. If an earlier attempt left staging files there, identify their owner and archive stale files before starting a fresh transaction.

In addition to the configuration archive, save the exact previous OpenClash IPK when available and a separate archive of its installed package payload. Use the installed package file list to capture actual files and symlinks, including local controller changes. Capture the active source and encrypted runtime, hidden or custom overwrite files, local proxy credentials, Provider caches, selector state, the current Mihomo binary, and relevant DNS/firewall UCI files. Store the archives with root-only access. A downgrade package may be a different build from the router's firmware package even when the main version is the same.

If the active YAML is AGE encrypted, verify that the new release's YAML extension can decrypt it using the matching release's UCI helpers and the existing keys. Keep the original YAML basename for lookup of its keys. Validate temporary decrypted input in a private directory and remove it afterward. Validate the existing overwrite hook and its expected post-regeneration behavior. Keep the core binary in place when only updating the plugin.

### Wait for forwarding and verify from a client

Mihomo's controller can accept requests while OpenClash is still programming forwarding rules or restarting dnsmasq. Poll within a bounded startup window for the controller, the firewall hooks used by the router's actual forwarding mode, and the DNS listener. On nftables, inspect the active chains and hooks. On a different firewall backend, use its corresponding readiness checks. Check the startup log for completion and capture the failed step if any check times out.

Once startup settles, verify the active configuration, expected Provider membership, user selections, and relevant custom policy. Compare the preserved Provider cache hashes if refreshing them was outside scope. Check LuCI through its normal HTTP service and test DNS plus one proxied HTTPS request from a LAN client. An unauthenticated LuCI response can be HTTP 403 and still serve its login form. Read the response content to distinguish that normal authentication flow from a 500 or a missing page.

### Recover a partial rollback

Check the installed version, package files, process, and forwarding rules separately. A package database that reports the previous version can coexist with missing shell helpers, LuCI files, and a stopped proxy. If downgrade reports missing paths, restore the saved old package payload as well as the matching configuration. Restore any affected DNS and firewall UCI, then start OpenClash and reload the web server actually installed on that router. Verify both the LuCI login page and client DNS/HTTPS before retrying.

In the 2026-11-19 Kwrt case, the initial upgrade passed controller and configuration checks, then triggered a rollback before forwarding readiness had been confirmed. The failure command was not retained. The downgrade reported the old version while a required OpenClash helper was missing. Restoring the saved payload and configuration recovered both services. Waiting for the controller and nftables rules on the next attempt, then testing from a client, verified OpenClash `0.48.002` and SubConverter-Extended `1.11.7-r0`. The two Provider caches remained usable, including the stale cache of the source returning HTTP 403. The lesson is to verify both stages of readiness and keep a file-level recovery path.
