# Changelog

## 2.0.1

- In v2 with `proxy_netlify`, the page loads `/misc/js/script.js` (the public name comes from `[params.plausible_defaults].proxy_script`, same convention as v1). `_redirects` maps that path to `https://plausible.io/js/<script_id>.js`. The `pa-` id no longer appears in the HTML, only in `_redirects`.
- v1 mode and v2 without the proxy are unchanged.

## 2.0.0

**Backward compatible.** The only change required to upgrade is the import path (`/v2`). A new Plausible script (one `pa-<id>.js` per site + `plausible.init`) is available, and enabled only when you set `script_id`. See the *Upgrading from v1 to v2* and *Migration to the new Plausible script (optional)* sections of the README.

- Changed (required): Go module path is now `github.com/divinerites/plausible-hugo/v2` (Go rule for a major version). Change your `module.imports` path, then `hugo mod get -u` and `hugo mod vendor`.
- Unchanged: **without `script_id`, the generated HTML, `_redirects` and CSP are identical to 1.22.3**, with one accepted difference : an empty `plausible_js.html` no longer writes `<script></script>` (the cause of an htmltest failure on a downstream Hugo site). Every v1 parameter, the v1 console warning for `custom_js_domain`, the i18n files, the CSP partials and the Hugo < 0.120 branch are those of 1.22.3. The only other byte of difference is the version number in the "Thanks for using plausible-hugo" HTML comment (stripped by `--minify`).
- Added: `script_id` parameter (`"pa-..."`). The module then writes the async script and the `plausible.init({...})` snippet instead of the v1 script, with one visible `if script_id` / `else` in `plausible_head.html` and in `plausible_redirects_netlify.html`. `domain` is not needed any more (only for `public_dashboard`). `outbound_link`, `file_downloads` and `file_downloads_types` are ignored in this mode (set them in the Plausible dashboard).
- Added (with `script_id`): the Netlify proxy serves `/misc/js/pa-<id>.js`, events go to `/misc/api/event` through the `endpoint` init option, `plausible_redirects_netlify.html` generates the rules and follows `selfhosted_domain`. `debug` in `hugo server` sets `captureOnLocalhost`, `hash_based_routing` sets `hashBasedRouting`.
- Added: `exampleSite/` to try both modes (`hugo --minify`, `--environment proxy`, `--environment legacy`).
- `custom_js_domain` is fully deprecated (use `proxy_netlify`). It still works in v1, with the same console warning as in 1.22.3, and is ignored in v2.
- v1 and v2 scripts are not tested by the developer in self-hosted mode.

## 1.22.3

- Fix Netlify proxy redirects for every script extension combination (1.22.3)
- Declare the minimum Hugo version as 0.126.3 (1.22.3)
- Fix README examples for params.plausible, hash routing, and the proxy script name (1.22.3)

## 1.22.0

- Solve issue 23 - safeURL for port in URL (1.22.0)

## 1.21.0

- Manage .Sites.First deprecation. Thanks to @marcbull (1.21.0)

## 1.20.0

- Manage site.IsServer deprecation (1.20.0)

## 1.19.6

- Remove the stupid false logic for netlify/outbound-link bug (1.19.6)

## 1.19.3

- Correct a bug in netlify redirect for outbound-links (1.19.3)

## 1.19.0

- Update script name to uptodate documentation = script.js (1.19.0)

## 1.18.0

- Add Hash-based routing (1.18.0). Thanks to Mike perryao.

## 1.17.0

- Add file download tracking (1.17.0). Thanks to marcbull.

## 1.16.0

- Replace 202 with 200 for the event (1.16.0) to follow new Netlify/plausible method.

## 1.15.0

- Add console hint for giving a star on github (1.15.0)

## 1.14.0

- Remove params example to manage new "Deep merge of theme Params" in hugo v0.84.0 (1.14.0)

## 1.13.0

- Use only defer to follow plausible.io advice (1.13.0)

## 1.12.0

- Replace 200 with 202 for the event (1.12.0) to follow plausible change method.

## 1.11.0

- Add 404 custom event (1.11.0)

## 1.10.0

- Add Proxying Plausible through Netlify (1.10.0) + refactoring

## 1.9.1

- Add Plausible dashboard switch (v1.9.1)

## 1.9.0

- Add embeded Plausible dashboard in your Hugo site (v1.9.0)

## 1.8.1

- Add Preconnect to required origins (v1.8.1)

## 1.8.0

- Add option for Outbound Links custom goal (v1.8.0)

## 1.7.6

- Revert to unsafe-inline (v1.7.6)

## 1.7.0

- Upgrade script-src CSP reporting because of inline script (v1.7.0)

## 1.6.1

- Bump version (module problems) (v1.6.1)

## 1.6.0

- Add front matter parameter plausible_custom_goal for specific page’s + specific custom goals (v1.6.0)
- Add debug option while in server mode (v1.6.0).

## 1.5.0

- Check variables & module versions (v1.5.0)

## 1.4.1

- Improve _headers domains with a partial (v1.4.1)

## 1.4.0

- Add warning for adding domain to CSP in HTML comments (v1.4.0)

## 1.3.0

- Add option for writing public plausible dashboard URL in comments (v1.3.0)

## 1.2.0

- add front-matter option whether the current page should be tracked (v1.2.0)

## 1.1.0

- add option for selfhosting (v1.1.0)

## 1.0.1

- easy integration for plausible.io (self hosted) and gohugo.io (v1.0.1)
