# FAQ

## What is Magewire?

Magewire is a server-driven UI framework for Magento 2. A component keeps its state and actions in PHP, renders through
a Magento `.phtml` template, and updates the existing page through a small browser runtime.

Magewire follows Livewire 3 concepts while integrating component construction, templates, requests, and configuration
with Magento.

## When is Magewire a good fit?

Magewire is useful when an interaction is naturally owned by server-side Magento code but still needs a responsive UI:
forms, selectors, configurators, cart tools, checkout steps, and account features are common examples.

Use ordinary server-rendered blocks for static output and Alpine for state that exists only in the browser. Choose a
Magewire component when the browser and PHP need to share state or invoke server-side behavior repeatedly without a full
page reload.

## How is Magewire versioned?

Magewire follows [semantic versioning](https://semver.org/), and its major version tracks Livewire's major version. That
is why Magewire V2 was skipped. Companion packages adopt the Magewire major they support, so packages such as
`magewirephp/magewire-hyva-theme` start their current line at `3.x`.

See [Versioning](versioning.md) for the complete policy.

## What are the main differences between V1 and V3?

Magewire V3 is a substantial rewrite built much closer to Livewire 3. It has a modular Feature and Mechanism
architecture, a new component resolver and request path, signed snapshots, a newer browser runtime, and different
property-binding defaults.

It includes a backwards-compatibility layer for common V1 behavior, but it is not a drop-in replacement for every V1
extension. See [V3 vs V1](v3-vs-v1.md) and the [Upgrade Guide](upgrade.md) before migrating custom components.

## Is Magewire V1 still supported?

Magewire V1 is no longer actively maintained. According to the
[core README](https://github.com/magewirephp/magewire), it may receive
security-related updates when necessary, but no new features or regular bug
fixes are planned. Upgrade to Magewire 3 for ongoing development and support.
Report suspected vulnerabilities privately under the repository's security
policy.

The latest 1.x release is 1.13.4, a security release for
[GHSA-jhmg-c9pm-87m6](https://github.com/magewirephp/magewire/security/advisories/GHSA-jhmg-c9pm-87m6) (High).
Install it on every environment that still runs Magewire 1.x, including while a migration to V3 is in progress. See
[Security advisories](../advanced/security.md#security-advisories).

## Does V3 contain every V1 feature?

There is no permanent one-to-one feature checklist: V3 replaces some V1 behavior, ports some through its compatibility
layer, and deliberately leaves other internals behind. The commonly used component lifecycle and directive workflows
are available, while custom V1 integrations may need to be redesigned.

Use [V3 vs V1](v3-vs-v1.md) for conceptual differences and the [Feature History](releases/feature-history.md) for the
released V3 surface.

## Can I upgrade an existing V1 component?

Yes. The [Upgrade Guide](upgrade.md) covers namespace changes, lifecycle semantics, property binding, JavaScript hooks,
and the optional backwards-compatibility attribute. Test the full interaction rather than only its initial render,
because many V1/V3 differences appear during hydration and browser updates.

Report reproducible framework defects through GitHub Issues. For implementation help, use the Magewire community
support channels.

<a id="can-magewire-be-used-with-luma-or-another-theme"></a>

## Can Magewire be used with Luma, Breeze, or another theme?

Yes, with a theme integration that loads compatible frontend assets and
coordinates Alpine and CSP behavior. Use `magewirephp/magewire-hyva-theme`
for Hyvä and [`swissup/module-breeze-magewire`](../theming/breeze.md) for
Breeze. For Luma or another theme without an integration package, build a
[compatibility module](../theming/compatibility-module.md) for the
theme's script and layout conventions.

Magento's admin area is supported separately through `magewirephp/magewire-admin`.

## Does Hyvä Checkout work with Magewire V3?

Yes. Install `magewirephp/magewire-hyva-checkout` for the Magewire 3 checkout integration. Legacy Hyvä Checkout
components written for Magewire V1 may also need Magewire's backwards-compatibility behavior while they are migrated.

See [Hyvä Checkout Backwards Compatibility](../theming/hyva-checkout-bc.md) for the current opt-in rules and migration
guidance.

## Can Magewire V1 and V3 run simultaneously?

No. They provide different versions of the same framework package and browser runtime. Migrate the installed component
set together, using the compatibility layer only as a temporary bridge for V1-style behavior running on Magewire V3.

## Where can I find the V1 documentation?

The archived V1 documentation is available in the
[`1.13.3` source tree](https://github.com/magewirephp/magewire/tree/1.13.3/docs). It describes an unsupported release and
should not be used as API documentation for Magewire 3.
