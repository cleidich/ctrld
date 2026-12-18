# Investigation: ctrld client names (ctrld #379, ControlHub feedback #30)

Investigated on 2026-12-18 with the read-only Control D API. Some IDs, MACs and IPs are masked.

## Symptoms

- [Control-D-Inc/ctrld#379](https://github.com/Control-D-Inc/ctrld/issues/379): ctrld sends `X-Cd-Host`, `X-Cd-Ip` and `X-Cd-Mac` on every DoH query. `GET /devices/<id>` reports `client_count: 5`, but `GET /devices/<id>/clients` returns `{"clients": []}`.
- [vishalvshekkar/controlhub-feedback#30](https://github.com/vishalvshekkar/controlhub-feedback/issues/30): in the ControlHub app, log entries from clients that ctrld discovered show a hex ID such as `c5fdf36ced9e`. The controld.com log shows `MacBookAir` for the same query. ControlHub lists no clients for the endpoint. Clients named in the DoH URL (`https://dns.controld.com/<resolver>/iphone-15`) show correctly.

## How ctrld identifies clients

- `newControlDHeaders` in `doh.go` sends the client's MAC, IP and hostname as headers. It sends `x-cd-os` only for queries from the router itself, and `x-cd-cpref` only when `client_id_preference` is set.
- When `client_id_preference` is unset, Control D keys the client by `hash(mac + host)` (see `docs/config.md`). That key is the 12-hex-character ID that ControlHub shows.
- Nothing in ctrld's request path differs between `--cd` provisioning and a manually configured DoH upstream. Only the source of the endpoint URL differs (`cmd/cli/cli.go`).

## API results

1. **ctrld's client data is stored correctly.** `GET /devices/<home-network>/clients` returned 33 clients, including:
   ```json
   "c5fdf36ced9e": {"ts": 1797621284, "host": "MacBookAir", "mac": "2e:5b:xx:xx:xx:xx", "ip": "172.20.x.x", "os": [], "vendor": "…"}
   ```
   The ID ControlHub shows maps to the correct hostname through the public API.
2. **The two kinds of client come back in different shapes.**
   - Clients named in the DoH URL are keyed by their name and have no `host`: `"iphone-15": {"ts": …, "os": []}`.
   - Clients from ctrld are keyed by the hash ID, and the name is only in `host`.
   - Some ctrld entries have `"ts": 0`, or no `host`, `mac` or `vendor`.
3. **`clients` changes JSON type.** It is an object keyed by client ID when it has entries, and an empty array (`[]`) when it has none.
4. **Control D API bug (reproduces #379).** Another endpoint on the account reports `client_count: 5` in `GET /devices`, while `GET /devices/<id>/clients` returns `[]`.
5. **The query-log API is not documented** on docs.controld.com. Which client fields ControlHub receives for each log entry is unverified. The SIEM log schema has both `client.id` and `client.name`.

## Conclusion

- **ctrld:** no change needed. Its headers reach Control D and are stored with the correct hostname.
- **ControlHub:** the display and listing bugs are in the app. It shows the client ID without resolving it through `host`. Its decoder probably also fails on the object/array `clients` shape or on entries with missing fields.
- **Control D API:** `client_count` disagrees with the clients list (finding 4). The `clients` type change (finding 3) should also be fixed in the API.
- **Rejected workaround:** putting a sanitized client name in the DoH URL path would make ControlHub show readable IDs. It would also re-key every existing client and split its analytics, and it would only hide the app bug.

## Draft comment for controlhub-feedback #30

> I checked this against the Control D API with a read-only token. The client name is in the API. It looks like ControlHub isn't using it.
>
> **The random string is a client ID, and the API maps it to the hostname.** In my first screenshot, ControlHub shows `c5fdf36ced9e`. `GET /devices/{device_id}/clients` has `"c5fdf36ced9e": {"host": "MacBookAir", "mac": "…", "ip": "…", …}`, the same name the controld.com log shows. Earlier I said I couldn't find that ID in my client list. Checking the raw API response, it is there.
>
> **The two kinds of client come back in different shapes.** A client named in the DoH URL is keyed by its name and has no `host` (`"iphone-15": {"ts": …, "os": []}`). A client that ctrld discovered is keyed by a 12-hex-character ID (derived from MAC + hostname), and the readable name is only in `host`. If the app shows the key, or the log's client ID, without looking up `host`, URL-named clients look right and ctrld clients show a hex string.
>
> **`clients` changes JSON type.** It is an object when the endpoint has clients and `[]` when it has none. My `home-network` endpoint returns 33 clients from the API, but ControlHub lists none, so the decoder may be failing on one of these shapes. Some ctrld entries also have `"ts": 0`, no `host`, or no `mac`/`vendor`.
>
> **Suggested fixes:**
> 1. Decode `clients` as a map keyed by client ID, and treat `[]` as an empty map.
> 2. Treat `host`, `mac`, `ip` and `vendor` as optional, and accept `ts: 0`.
> 3. Display name: an alias if set, then `host`, then the client ID. If the log entries include a client name (the SIEM schema has `client.name` next to `client.id`), use that first.
>
> I'm happy to test a build or run more API calls.

## Draft comment for ctrld #379

> More data on this, from a second account with several endpoints, tested with a read-only API token.
>
> **ctrld's client info reaches Control D and is stored correctly.** On my UniFi endpoint that runs ctrld (DoH, `send_client_info` default), `GET /devices/{device_id}/clients` returns 33 clients. Each is keyed by `hash(mac + host)` and has the hostname, MAC and IP that ctrld sent, for example `"c5fdf36ced9e": {"host": "MacBookAir", "mac": "…", "ip": "…", …}`. So the `X-Cd-*` headers work as intended.
>
> **I can reproduce the API side of this issue.** Another endpoint on the same account reports `"client_count": 5` in `GET /devices`, but `GET /devices/<id>/clients` returns `{"body": {"clients": []}, "success": true}`. That is the same mismatch as in the report above, and it needs a fix in the Control D API, not in ctrld.
>
> **Related API inconsistency:** `clients` is an object keyed by client ID when it has entries, but `[]` when empty.
>
> **Not caused by ctrld:** ControlHub shows hex client IDs where names should be (vishalvshekkar/controlhub-feedback#30). The API maps those IDs to the correct `host`, so that problem is in the app.
