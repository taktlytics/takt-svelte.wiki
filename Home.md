<div align="center">

<img src="https://raw.githubusercontent.com/sveltejs/branding/master/svelte-logo.svg" alt="Svelte" width="80" height="80" />

# @vskstudio/takt-svelte

**Idiomatic [Svelte](https://svelte.dev) wrapper for [Takt](https://github.com/uyangx/takt-core) privacy-friendly analytics.**

[![npm version](https://img.shields.io/npm/v/@vskstudio/takt-svelte?color=ff3e00&logo=npm)](https://www.npmjs.com/package/@vskstudio/takt-svelte)
[![Svelte](https://img.shields.io/badge/Svelte-5.19%2B-ff3e00?logo=svelte&logoColor=white)](https://svelte.dev)
[![bundle size](https://img.shields.io/bundlephobia/minzip/@vskstudio/takt-svelte?color=ff3e00&label=element%20gzip)](https://bundlephobia.com/package/@vskstudio/takt-svelte)
[![license](https://img.shields.io/npm/l/@vskstudio/takt-svelte?color=ff3e00)](./LICENSE)

</div>

---

A thin, SSR-safe Svelte 5 layer over [`@vskstudio/takt-core`](https://www.npmjs.com/package/@vskstudio/takt-core). Built with runes; it changes nothing about the wire payload or privacy logic — it just makes the core feel native in a Svelte app.

- **SSR-safe** — the browser SDK only initializes in `onMount`, so there is no server-side `window` access and no hydration mismatch.
- **Automatic SPA pageviews** — client-side navigations are tracked out of the box.
- **Three integration styles** — a component, a framework-agnostic web component, and a Svelte action — pick what fits.
- **Privacy inherited from core** — Do Not Track, opt-out, localhost/private-IP exclusion, and query-string scrubbing all come from `@vskstudio/takt-core`.

## Install

```bash
pnpm add @vskstudio/takt-svelte @vskstudio/takt-core
```

`@vskstudio/takt-core` and `svelte` (`^5.19.0`) are peer dependencies. Since 0.8.0 (route redaction), the core peer is `>=0.10.0`; earlier releases accept `>=0.9.0`. Since 0.10.0, the core peer is `>=0.12.1`.

## Choosing a style

| Style | Import | Use it when |
| --- | --- | --- |
| **A — Component** | `@vskstudio/takt-svelte` | You're in a Svelte / SvelteKit app and want the idiomatic path. |
| **B — Web component** | `@vskstudio/takt-svelte/element` | You're in plain HTML or a non-Svelte framework. |
| **C — Action** | `@vskstudio/takt-svelte/actions` | You want to wire `init()` yourself and track events declaratively. |

## A — Idiomatic component

Place `<Takt />` once (e.g. in `+layout.svelte`):

```svelte
<script>
  import { Takt } from '@vskstudio/takt-svelte'
</script>

<Takt domain="exemple.fr" outbound files />
```

Track custom events anywhere with `useTakt()`:

```svelte
<script>
  import { useTakt } from '@vskstudio/takt-svelte'
  const takt = useTakt()
</script>

<button onclick={() => takt.track('Signup', { props: { plan: 'pro' } })}>
  S'inscrire
</button>

<button
  onclick={() =>
    takt.track('Purchase', {
      props: { plan: 'pro' },
      revenue: { amount: '29.00', currency: 'EUR' },
    })}
>
  Acheter
</button>
```

`useTakt()` never throws — before `<Takt />` mounts it returns a no-op instance.

Consent calls on that no-op are real: `optOut()`, `optIn()` and `isOptedOut()`
delegate to the core module functions, which read and write the `takt_ignore`
localStorage flag directly. A cookie banner can record the visitor's choice
before `<Takt />` has mounted, and the instance created later honours it.

### Consent

`optOut`, `optIn` and `isOptedOut` are exported from the package root (and from
`./actions`). They need no instance:

```svelte
<script>
  import { optOut, optIn, isOptedOut } from '@vskstudio/takt-svelte'

  let optedOut = $state(isOptedOut())
</script>

<button onclick={() => { optOut(); optedOut = isOptedOut() }}>Refuser la mesure</button>
<button onclick={() => { optIn(); optedOut = isOptedOut() }}>Accepter la mesure</button>
```

`isOptedOut()` reads localStorage, so call it in the browser (in `onMount` or an
event handler) when the component is server-rendered.

### Route redaction

Since 0.8.0 (with `@vskstudio/takt-core` 0.10.0). The query string is stripped by default, but path segments are sent as they are: `/verify/abc123` leaks the token. `redactRoutes` lists the sensitive routes, and a matching path is sent as its pattern. Every other path keeps its real value, so per-page stats stay intact.

```svelte
<Takt domain="exemple.fr" redactRoutes={['/verify/[token]', '/reset/[code]', '/invoices/[id].pdf']} />
```

Patterns accept SvelteKit syntax (`[param]`, `[[optional]]`, `[...rest]`, `(group)`) as well as `:param`, `:param?`, `*` and `**`. The rule covers the page URL, same-origin referrers, file download destinations and 404 paths.

For a fully private app, `routeTemplates` sends every page as its route template: `/blog/hello` becomes `/blog/[slug]`. The package does not depend on SvelteKit, so you pass the resolver yourself. In SvelteKit, read it from `page.route.id`:

```svelte
<script>
  import { page } from '$app/state'
  import { Takt } from '@vskstudio/takt-svelte'
</script>

<Takt domain="exemple.fr" routeTemplates routeTemplate={() => page.route.id} />
```

Route groups such as `(marketing)` in `page.route.id` are removed by core, so `/(marketing)/blog/[slug]` is sent as `/blog/[slug]`. When the resolver returns `null` (no matched route), `redactRoutes` still applies and the real path is sent otherwise. On a public site this mode merges every article into one row, so prefer `redactRoutes` there. The CDN snippet does not support these options. Details and pattern syntax: [core wiki, Privacy](https://github.com/taktlytics/takt-core/wiki/Privacy#route-redaction).

Since 0.10.0 (with `@vskstudio/takt-core` 0.12.1), a path that cannot be decoded, such as one with a malformed percent escape, is sent as `/[redacted]` by default, since the raw value may hide a secret. Pass `redactUndecodablePaths={false}` to decode it leniently instead.

### `<Takt />` props

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `domain` | `string` | `location.hostname` | Site id |
| `endpoint` | `string` | `/api/event` | Ingestion URL |
| `outbound` | `boolean` | `false` | Track outbound link clicks |
| `files` | `boolean \| string[]` | `false` | Track file downloads (optional ext list) |
| `spa` | `boolean` | `true` | Auto pageview on client navigation |
| `respectDnt` | `boolean` | `true` | Honour Do Not Track |
| `excludeLocalhost` | `boolean` | `true` | Skip localhost / private IPs |
| `exclude` | `string[]` | — | Path prefixes never tracked, e.g. `['/app', '/account']` (segment-bounded, checked at send time) |
| `debug` | `boolean` | `false` | Log each payload to the console (`console.debug`) before sending it |
| `scrubUrl` | `(url: string) => string` | – | Transform each URL before it is sent: the page URL and the `props.url` of outbound clicks and file downloads. Function prop only, not available as an element attribute |
| `redactRoutes` | `string[]` | none | Route patterns sent as the pattern instead of the real path, e.g. `['/verify/[token]']`. See [Route redaction](#route-redaction) |
| `routeTemplates` | `boolean` | `false` | Send every page as its route template (needs `routeTemplate`) |
| `routeTemplate` | `() => string \| null \| undefined` | none | Returns the current route template, e.g. `() => page.route.id` in SvelteKit. Used when `routeTemplates` is on |
| `redactUndecodablePaths` | `boolean` | `true` | Send an undecodable path as `/[redacted]`. `false` decodes it leniently. Since 0.10.0. |
| `track404` | `boolean` | `false` | Report 404 pages. |

## B — Web component

For plain HTML or non-Svelte frameworks:

```js
import '@vskstudio/takt-svelte/element'
```

```html
<takt-analytics domain="exemple.fr" outbound files></takt-analytics>
```

Importing the subpath registers `<takt-analytics>` automatically; `defineTaktElement()` is also exported for explicit, guarded registration.

Attributes mirror the `<Takt />` props, with two differences: `files` is boolean-only (the element can't take an extension array, so for a custom list use `<Takt />` or the actions API), and the privacy flags (`spa`, `respectDnt`, `excludeLocalhost`) default to `true` and are opted out with the explicit string value `"false"` (e.g. `spa="false"`). `exclude` accepts a comma-separated list of path prefixes: `exclude="/app,/account"`. The `debug` attribute enables debug logging when present; `debug="false"` forces it back off. `redact-routes` takes a comma-separated list of route patterns: `redact-routes="/verify/[token],/reset/:code"`. `routeTemplates` and `routeTemplate` have no attribute form, since the element has no router: use `<Takt />` or `init()`. `file-extensions` (comma-separated) restricts `files` to those extensions, and `redact-undecodable-paths="false"` decodes undecodable paths leniently.

## C — Functional / actions

Wire init yourself and track declaratively:

```svelte
<script>
  import { init, taktEvent } from '@vskstudio/takt-svelte/actions'
  init({ domain: 'exemple.fr' })
</script>

<button use:taktEvent={{ name: 'Signup', props: { plan: 'pro' } }}>
  S'inscrire
</button>

<button
  use:taktEvent={{
    name: 'Purchase',
    props: { plan: 'pro' },
    revenue: { amount: '29.00', currency: 'EUR' },
  }}
>
  Acheter
</button>
```

The action re-reads its parameter on every change, so a reactive `name`, `props`, or `revenue` is always tracked with its latest value; the click listener is removed automatically when the node is destroyed.

The subpath also re-exports core's `init`, `track`, `pageview` and the consent functions `optOut`, `optIn`, `isOptedOut`. The consent functions work with or without `init()`. `init()` takes the core options directly, so `redactRoutes`, `routeTemplates` and `routeTemplate` work there as on `<Takt />`.

| `taktEvent` parameter | Type | Required | Effect |
| --- | --- | --- | --- |
| `name` | `string` | yes | Event name sent on click |
| `props` | `Record<string, string>` | no | Custom properties |
| `revenue` | `{ amount: string; currency: string }` | no | Revenue attached to the event |

## Widgets

Thin wrappers over Takt's server-rendered widgets. `<TaktBadge />` is an `<img>` pointing at the badge SVG; `<TaktEmbed />` is an `<iframe>` for the embed page. Both accept `host` to target a self-hosted Takt and pass through extra attributes (`class`, `style`, …); the controlled `src` cannot be overridden.

```svelte
<script>
  import { TaktBadge, TaktEmbed } from '@vskstudio/takt-svelte'
</script>

<TaktBadge domain="exemple.fr" variant="d" glyph="unplug" />
<TaktEmbed domain="exemple.fr" theme="dark" />
```

### `<TaktBadge />` props

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `domain` | `string` | — | Site the badge reports stats for |
| `variant` | `'a' \| 'b' \| 'd'` | — | Visual variant |
| `glyph` | `'unplug' \| 'dash' \| 'off' \| 'eyeoff'` | — | Glyph rendered on the badge |
| `lang` | `'fr' \| 'en'` | — | Badge label language |
| `host` | `string` | same-origin | Override the Takt host |
| `alt` | `string` | `"takt"` | Image alt text (overridable) |

`loading="lazy"` and `decoding="async"` are set by default.

### `<TaktEmbed />` props

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `domain` | `string` | — | Site the embed reports stats for |
| `theme` | `'light' \| 'dark' \| 'auto'` | — | Color theme |
| `lang` | `'fr' \| 'en'` | — | Embed language |
| `host` | `string` | same-origin | Override the Takt host |
| `width` | `number` | `404` | iframe width |
| `height` | `number` | `264` | iframe height |
| `title` | `string` | `"takt"` | iframe title |

The embed `<iframe>` is security-hardened: it is `sandbox`ed (`allow-scripts allow-same-origin`) and pinned to `referrerpolicy="strict-origin-when-cross-origin"`. Both are applied after the pass-through attributes, so a consumer cannot weaken them. `loading="lazy"` is set by default.

`host` must be an absolute `http(s)` URL (validated by core, which reduces it to its origin, dropping any path or query). An empty `host` means same-origin.

For raw numbers, `createStats` is re-exported from core:

```ts
import { createStats } from '@vskstudio/takt-svelte'

const stats = createStats({ domain: 'exemple.fr' })
const summary = await stats.summary({ period: '7d' })
```

## Svelte version support

Entries **A** (`<Takt />`, `useTakt()`) and **C** (`./actions`) ship as Svelte
source built with runes and require `svelte@^5.19.0`. Entry **B** (`./element`)
ships as a pre-compiled, self-contained bundle, so it works regardless of the
host's Svelte version (or with no Svelte at all). CI builds against the 5.19
floor and the latest release.

## License

MIT

---
Source: [github.com/taktlytics/takt-svelte](https://github.com/taktlytics/takt-svelte) · npm [`@vskstudio/takt-svelte`](https://www.npmjs.com/package/@vskstudio/takt-svelte) · core wiki: [Takt — Vanilla JS](https://github.com/taktlytics/takt-core/wiki)
