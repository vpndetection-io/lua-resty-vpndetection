# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection) VPNDetection OpenResty Library

[![release](https://img.shields.io/github/v/release/vpndetection-io/lua-resty-vpndetection)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/vpndetection-io/lua-resty-vpndetection)](LICENSE)

Know in [OpenResty](https://openresty.org) whether a visitor is on a VPN, Tor or a proxy before any of your own code runs for them. The library looks each new visitor's IP address up with [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection), refuses the ones you name, and leaves the answer about everyone else where your Lua and your app can read it.

nginx without Lua takes our [nginx module](https://github.com/vpndetection-io/nginx-plugin), which has the same rules.

## Getting Started

Say a campsite opens its summer bookings at noon, and one script behind Tor holds forty pitches by five past. With this in `nginx.conf` the script gets a `403` before the booking app starts any work:

```nginx
events {}

http {
    resolver 1.1.1.1 8.8.8.8;
    resolver_timeout 3s;
    lua_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;
    lua_ssl_verify_depth 3;
    lua_shared_dict vpndetection 16m;

    init_by_lua_block {
        require("resty.vpndetection").setup({
            api_key = "YOUR_API_KEY",
            block = { "tor" },
        })
    }

    server {
        listen 80;
        server_name campsite.example.com;

        location / {
            access_by_lua_block { require("resty.vpndetection").access() }
            proxy_set_header Host $host;
            proxy_pass http://127.0.0.1:3000;
        }
    }
}
```

To run it:

1. [Sign up](https://app.vpndetection.io/auth/signup?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection) and copy your key from the console. It's free, without a card, and enough to recognize VPNs, Tor and privacy relays.
2. Install the library [from LuaRocks](https://luarocks.org/modules/vpndetection/lua-resty-vpndetection). That brings [lua-resty-http](https://github.com/ledgetech/lua-resty-http) along, which it sends its requests with:

```bash
sudo luarocks --lua-version=5.1 --tree=/usr/local install lua-resty-vpndetection
```

No LuaRocks on that server? The library is one file, so you can put it there yourself:

```bash
opm get ledgetech/lua-resty-http
sudo curl -fsSL -o /usr/local/openresty/site/lualib/resty/vpndetection.lua \
  https://raw.githubusercontent.com/vpndetection-io/lua-resty-vpndetection/main/lib/resty/vpndetection.lua
```

3. Take the lines you need from the file above, and load them with `sudo openresty -t && sudo openresty -s reload`. OpenResty won't start on a setting that's wrong, and its error says which.

OpenResty finds our API through the `resolver`, and your own network's DNS server does as well as the public ones above. The certificates are in `/etc/pki/tls/certs/ca-bundle.crt` on Red Hat, Fedora and Amazon Linux. nginx takes only one `init_by_lua_block`, so if you have one already, put the call in there.

Your key doesn't have to be in that file. Write `api_key = os.getenv("VPNDETECTION_API_KEY")` and put `env VPNDETECTION_API_KEY;` on the first line of `nginx.conf`.

## Make sure it sees the visitor

If a load balancer or a CDN stands in front, every visitor has its address until you name its ranges in the `server` block. nginx then reads the visitor's from the header:

```nginx
    set_real_ip_from 10.0.0.0/8;
    real_ip_header X-Forwarded-For;
    real_ip_recursive on;
```

Whoever is in those ranges can claim any address, so name your proxy's and no others. The header has [another name behind some CDNs](https://docs.vpndetection.io/get-started/visitor-address?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection).

## Decide in your own Lua

A family that books from a hotel's VPN is worth an email to confirm, and not a refusal. After `access` the answer is in `ngx.ctx.vpndetection`, for every later phase of the request:

```lua
require("resty.vpndetection").access()

local found = ngx.ctx.vpndetection.found
if found and not found.flags.relay and found.flags.vpn then
    ngx.req.set_header("X-Confirm-By-Email", "1")
end
```

`found` is missing when no answer came, and `error` beside it says why. A flag your key doesn't answer is `nil`, which means nobody looked, never that the visitor is clean. The check for `relay` comes first because that's where iPhones with iCloud Private Relay are.

`lookup("185.65.134.1")` answers the same about any address you have, or returns `nil` and the reason. It makes a request, so call it in a phase that may, such as `content_by_lua_block`.

## Rules for one location

The people who run the campsite sign in at `/office`, never from a rented server. Name a policy in `setup`, with only what it changes:

```lua
require("resty.vpndetection").setup({
    api_key = "YOUR_API_KEY",
    block = { "tor" },
    policies = {
        office = { block = { "tor", "vpn", "hosting" } },
    },
})
```

That location then has `access_by_lua_block { require("resty.vpndetection").access("office") }`. To lift one of the server's lists there, set it to `false` in the policy, as in `allow_countries = false`. An empty list keeps the server's, so a variable you forgot to set opens nothing.

If it also has `satisfy any` and a password, put `ngx.exit(ngx.DECLINED)` after the call. OpenResty takes a Lua block that simply ends as permission, and the password is never asked for.

## Read the visitor

An app behind `proxy_pass` or `fastcgi_pass` gets the answer in headers, one for each thing that's known. `access` first drops whatever the visitor sent under these names. A location that skips the check and still reaches the app should call `strip()`, which does that alone.

| Header | Example | What it says |
| --- | --- | --- |
| `X-VPNDetection-VPN` | `1` | `1` for a VPN, `0` for none |
| `X-VPNDetection-VPN-Provider` | `mullvad` | which VPN service, if that's known |
| `X-VPNDetection-Tor` | `0` | `1` for a Tor node |
| `X-VPNDetection-Proxy` | `0` | `1` for a public, residential, mobile, datacenter or ISP proxy |
| `X-VPNDetection-Relay` | `0` | `1` for iCloud Private Relay or a company gateway |
| `X-VPNDetection-Hosting` | `1` | `1` for a server at a hosting or cloud provider |
| `X-VPNDetection-Country` | `NL` | the address's country, in two letters |
| `X-VPNDetection-City` | `Amsterdam` | its city, in UTF-8 |
| `X-VPNDetection-ASN` | `39351` | the number of the network it's on |
| `X-VPNDetection-AS-Name` | `31173 Services AB` | who runs that network |
| `X-VPNDetection-Network-Type` | `hosting` | `isp`, `hosting`, `business`, `education` or `government` |
| `X-VPNDetection-Company` | `31173 Services Netherlands` | the company that uses the address |
| `X-VPNDetection-Company-Domain` | `31173.se` | that company's domain |
| `X-VPNDetection-Company-Type` | `business` | what kind of company it is |
| `X-VPNDetection-Matched` | `vpn,hosting` | which of your rules the visitor met |
| `X-VPNDetection-Error` | `quota_exceeded` | why no answer came |

A log format reads them as `$http_x_vpndetection_vpn` and so on.

## Signals

What `block` can name:

| Signal | Who it refuses | Answered for |
| --- | --- | --- |
| `vpn` | people on a VPN, a company's or their own included | a free key |
| `tor` | Tor users | a free key |
| `relay` | iPhone and Mac users with iCloud Private Relay, and staff behind a company gateway | a free key |
| `hosting` | servers and the scripts that run on them | a paid plan |
| `pubproxy` | users of the open proxies anyone can find in a list | a paid plan that includes it |
| `resproxy` | whoever rents a home connection as a proxy, and the household it belongs to | a paid plan that includes it |
| `mobproxy` | the same on a phone network, where one address holds a crowd | a paid plan that includes it |
| `dcproxy` | users of proxies that run in datacenters | a paid plan that includes it |
| `ispproxy` | users of proxies on an internet provider's addresses | a paid plan that includes it |
| `smtp` | addresses that run a mail server | a paid plan that includes it |

One that your key doesn't answer never matches, and the error log tells you once an hour. Which plan answers what is on the [pricing page](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection).

**A privacy relay is never refused for `hosting` or a proxy signal.** Many of its addresses are on hosting networks or in proxy pools as well, and those rules would turn iPhones away. `vpn` does count, since a few company gateways share an address with a VPN service. **A crawler whose operator vouches for its address always gets in**, if your plan answers that. If it doesn't, list the ranges Google and Bing publish in `allow_ips` before you refuse `hosting`, or your pages leave their results.

## Settings

A list can also be text with commas or spaces between, the way an environment variable holds one.

| Setting | At first | What it's for |
| --- | --- | --- |
| `api_key` | | your key |
| `block` | | the signals to refuse, from the table above |
| `action` | `block` | `log` lets everyone in and only names what matched, a good first week |
| `allow_ips` | | addresses and ranges to leave alone, such as your office; they're never looked up |
| `block_countries` | | countries to refuse, as `{ "CU", "IR", "KP" }` |
| `allow_countries` | | the only countries to let in; use this one or the one above |
| `block_asns` | | networks to refuse, as `AS64500` |
| `block_companies` | | companies to refuse by domain or full name, with semicolons between if it's text |
| `block_message` | | your own sentence for the page a visitor your rules refuse reads |
| `fail_closed` | `false` | `true` refuses everybody while no answer comes |
| `forward` | `true` | `false` sends the app only `Matched` and `Error` |
| `timeout_ms` | `2500` | how long a visitor may wait for a lookup |
| `cache_ttl` | `3600` | how many seconds an answer is kept |
| `dict` | `vpndetection` | the `lua_shared_dict` the answers are kept in |
| `policies` | | rules by name, as in [Rules for one location](#rules-for-one-location) |

A country rule needs `vpn` next to it, or a VPN gets people round it.

## When no answer comes

The visitor gets in unchecked after `timeout_ms`, and just as fast when your key is refused or your [quota](https://docs.vpndetection.io/api/rate-limits?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection#past-your-quota) is used up. `X-VPNDetection-Error` has the reason. Finding our API's address comes on top of that and is bounded by `resolver_timeout`. Three failures in a row, and the library stops asking for half a minute, so an outage doesn't slow everybody down.

One lookup an hour covers an address, for all of OpenResty's workers and for requests that arrive together.

## What leaves your server

`https://api.vpndetection.io` gets the visitor's IP address and your key. It gets nothing for a private address or one you allow, and it never gets the visitor's headers, cookies or the page they asked for.

## Working on the library

`bash scripts/e2e.sh` tries the rules and then runs the library in two releases of OpenResty, in Docker.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=lua-resty-vpndetection)

## License

This project is licensed under the [MIT License](LICENSE).
