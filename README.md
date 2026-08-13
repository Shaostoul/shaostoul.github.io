# united-humanity.us mirror

Read-only static mirror of [united-humanity.us](https://united-humanity.us),
the HumanityOS website. It exists so the site stays reachable when the
primary server is down (hosting outages, maintenance, null-routes).

- Source of truth: [Shaostoul/Humanity](https://github.com/Shaostoul/Humanity) (`web/` + `data/` + `assets/`)
- Refreshed hourly by the `mirror` workflow (pull-based; manual runs via the Actions tab)
- Live features (chat, accounts, market API) need the primary server and
  show their offline states here; downloads come from GitHub Releases and
  always work.

Full resilience architecture: `docs/admin/site-resilience.md` in the main repo.
