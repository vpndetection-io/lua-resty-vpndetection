# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.1.2 - 2026-12-28

### Fixes

- Ask a visitor who couldn't be looked up to try again in a minute. With `fail_closed` on, they read your `block_message`, which may tell them to turn off a VPN they don't have ([`13889dc`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/13889dc90304698593a412f5978a8e5b86c7e692))

## 1.1.1 - 2026-12-27

### Fixes

- Answer `lookup(ngx.var.remote_addr)` from what `access` found, on a listener for IPv4 and IPv6. It asked again, and found nothing in the log phase ([`368017c`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/368017ced05314c8f8099853218cb02dae65aed4))
- Look visitors up in `server_rewrite_by_lua` and `ssl_client_hello_by_lua` too ([`368017c`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/368017ced05314c8f8099853218cb02dae65aed4))
- In `spared`, drop what a visitor sends under the library's own header names, as `access` does. The app behind it could take them for ours ([`368017c`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/368017ced05314c8f8099853218cb02dae65aed4)), ([`b835c1a`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/b835c1af96024e77f5b0060aac3ae6e505e7c699))

## 1.1.0 - 2026-12-26

A policy lifts one of the server's lists with `false` now. If yours has an empty table there, such as `allow_countries = {}`, write `false` in its place.

### Features

- Ask with `spared` whether a visitor would go through without a lookup, in a plugin for another gateway that can't read its key ([`b8ee642`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/b8ee642f0359cd2bbfe5d56bdd0386f7a477729e))

### Fixes

- Keep the server's list where a policy's is empty, as `{ os.getenv("OFFICE") }` is while that variable is unset. A policy with such an `allow_countries` let every country in ([`b8ee642`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/b8ee642f0359cd2bbfe5d56bdd0386f7a477729e))

## 1.0.2 - 2026-12-26

### Fixes

- Drop a visitor's own headers under the library's names in any spelling, `X~VPNDetection-Tor` too. With nginx's `ignore_invalid_headers off`, an app server that reads every mark in a name as a dash took one for the real header ([`aa89054`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/aa890546acaca5577d84d04866db5d38dc55aa72))

## 1.0.1 - 2026-12-26

### Features

- Install the library from LuaRocks, with lua-resty-http beside it ([`1694e5e`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/1694e5eb1e0e99cdbaaf748e8be956d2b150dd15)), ([`233c7bb`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/233c7bba763d94403f207492972af66cd2e2adfa))

### Fixes

- Leave the server's list in place where a policy's own is blank text, as an unset variable leaves it. With a blank `allow_countries` that policy let every country in, and with a blank `block` everybody. An empty table, `{}`, still lifts the server's list ([`71f0f5b`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/71f0f5b918946782a99fab407db11b93bc38a993)), ([`233c7bb`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/233c7bba763d94403f207492972af66cd2e2adfa))

## 1.0.0 - 2026-12-26

### Features

- Refuse visitors who come through Tor, a VPN or a proxy in OpenResty, or let them in and hand the answer to your Lua and your app ([`5416e84`](https://github.com/vpndetection-io/lua-resty-vpndetection/commit/5416e84f711913680aaacb21a7734dbb23bcf54f))
