# orphanwp

What WordPress plugins create in the database, and what they leave behind after you uninstall them.

It covers every plugin on WordPress.org with at least 1,000 active installs, plus every WordPress branch. The data comes from an automated scan of each plugin's code and a real install, use and uninstall test.

Search it in your browser: https://hamza-mairaj.github.io/orphanwp

## Free API

No key needed. All files are JSON.

Base URL: `https://hamza-mairaj.github.io/orphanwp`

| File | What you get |
|---|---|
| [`/plugins.json`](https://hamza-mairaj.github.io/orphanwp/plugins.json) | All plugins |
| [`/plugins/woocommerce.json`](https://hamza-mairaj.github.io/orphanwp/plugins/woocommerce.json) | One plugin, latest scanned version |
| `/plugins/woocommerce/{version}.json` | One plugin, a specific version. See `versions` in the plugin file |
| [`/core.json`](https://hamza-mairaj.github.io/orphanwp/core.json) | All scanned WordPress versions |
| `/core/{version}.json` | One WordPress version |
| [`/names/option/wo.json`](https://hamza-mairaj.github.io/orphanwp/names/option/wo.json) | Which plugins create a name |

## Find who owns a name

Files in `names` are grouped by type, then by the first two characters of the name.

1. Remove `{prefix}` if the name starts with it.
2. Take the first two characters in lowercase.
3. Replace anything that is not a to z or 0 to 9 with `_`. If there is only one character, add `_`.

So the option `woocommerce_version` is in `/names/option/wo.json` and the post meta `_edit_lock` is in `/names/post_meta/_e.json`. The slug `wordpress` means WordPress itself. A name that starts with a changing part is in `__.json`.

## Fields

| Field | Meaning |
|---|---|
| `type` | option, transient, table, post_meta, user_meta, term_meta, comment_meta, wc_meta, cron, scheduled_action, post_type, taxonomy, role or capability |
| `name` | `*` is a part that changes. `{prefix}` is the table prefix. Table names have no prefix |
| `match` | `exact`, `specific` (a clear start, then `*`) or `vague` (can match data of other plugins) |
| `in_code` | The plugin's code can create it |
| `seen_live` | It was in the database during the live test |
| `left_behind` | `true` if still there after uninstall, `false` if removed, `null` if not known |
| `autoload` | For options seen live, the autoload value |
| `location` | File and line in the plugin |

`wc_meta` is WooCommerce order or product meta, which can be in several tables. Transients are listed without the `_transient_` part.

## Before you delete anything

* Make a backup.
* Never delete using `vague` names.
* Many plugins share the same data, such as the `actionscheduler_actions` table. Keep it if any plugin that uses it is still installed.
* The scan is automated and can be wrong or incomplete. Check the rows first.

## License

The dataset is free to use, also in commercial products, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please give credit with a link, for example:

> Plugin data from [orphanwp](https://github.com/hamza-mairaj/orphanwp), CC BY 4.0

If you changed the data, say so. The data comes as is, without warranty. Plugin names belong to their owners.

## Other Products

Also check out our other WordPress products.

* [BerqWP](https://berqwp.com/): Page speed, cache and Core Web Vitals optimization.
* [WP Replai](https://wpreplai.com/): An AI support agent that lives inside your site. It answers questions, walks visitors through fixes, qualifies leads and passes on to your team only when it should.
* [ElizaWP](https://elizawp.com/): SEO MCP for AI agents that researches, writes and publishes for WordPress.
* [CanvoWP](https://canvowp.com/): A completely free website builder plugin made for agents. No blocks, no bloat.
* [WP313](https://wp313.com/): Build and maintain WordPress sites at scale with AI agents. Made for freelancers and agencies.
* [CommunityDesk](https://wordpress.org/plugins/communitydesk/): Help desk and support ticket system.
* [Berq Markdown](https://wordpress.org/plugins/berq-markdown/): Makes a markdown version of your pages for AI agents, automatically.
* [Berq Used CSS](https://wordpress.org/plugins/berq-used-css/): Removes unused CSS automatically.
* [Camouflage Security](https://wordpress.org/plugins/camouflage/): Static WordPress firewall and PHP isolation.
* [Footloom Analytics](https://wordpress.org/plugins/footloom/): A self hosted alternative to Google Analytics.
* [Seenli Blocks](https://wordpress.org/plugins/seenli-blocks/): Blocks that show only to logged in users or to certain user roles.
* [Barlapse](https://wordpress.org/plugins/barlapse/): Fixes an overflowing admin bar in the WordPress admin.
