# Upgrade Notes

These notes cover upgrades between Magewire V3 releases. Minor releases are backward compatible for documented APIs,
but they can change default presentation, layout structure, and companion package requirements. For a move from V1,
see [Upgrade](../upgrade.md).

## 3.7.2 to 3.8.0

3.8.0 adds `redirectRoute()` and fixes a set of production, multi-store, CSP, and V1-compatibility bugs. It removes no
documented API. Coming from 3.7.1 or earlier, apply [3.7.1 to 3.7.2](#371-to-372) first.

### Check the companion packages first

| Package | Latest release | Accepts 3.8.0 |
|---|---|---|
| `magewirephp/magewire-hyva-theme` | 3.1.2 (requires `>=3.7`) | Yes, but see [legacy browser events](#legacy-browser-events) |
| `magewirephp/magewire-hyva-checkout` | 3.1.1 (requires `~3.7.1`) | **No** |
| `magewirephp/magewire-admin` | 3.0.0 (requires `^3.0`) | Yes |

!!! warning "Hyvä Checkout projects stay on 3.7.2 for now"
    `~3.7.1` allows 3.7.x only, so Composer cannot install 3.8.0 next to `magewirephp/magewire-hyva-checkout` 3.1.1.
    Stay on 3.7.2 until a checkout release accepts 3.8.

    Do not force the upgrade. Checkout 3.1.0 requires `>=3.7`, so a root requirement of `^3.8` can make Composer
    downgrade the checkout package to 3.1.0 and drop the 3.1.1 fix for
    [newly mounted components](../../theming/hyva-checkout-bc.md). If `composer update` proposes that downgrade,
    discard the lockfile change.

### Update the package

```shell
composer update magewirephp/magewire --with-all-dependencies
composer show magewirephp/magewire
bin/magento setup:upgrade
```

If a root-level constraint holds core on 3.7, raise it, for example to `^3.8`. In production mode, also compile DI and
deploy static content as usual.

### Legacy browser events

Before 3.8.0, V1's `dispatchBrowserEvent()` forwarded to `dispatch()`. Since 3.8.0, core keeps each call in the
component's legacy browser-event queue with its original `event` and `data`, and a companion package delivers it with
V1's `event.detail` shape: `{}` for no data, `{id: 5}` for an associative array or object, and `"saved"` for a
string.

!!! danger "Not delivered with `magewirephp/magewire-hyva-theme` 3.1.2"
    The browser handler for that queue ships in the next `magewirephp/magewire-hyva-theme` release. With 3.1.2 or
    without the theme package, `dispatchBrowserEvent()` calls do not reach the browser, and no error is raised.

Before you upgrade, search for `dispatchBrowserEvent(`. For each call, either wait for the theme release or move to
`dispatch()` with named arguments, which reaches the browser as a normal component event:

```php
// V1
$this->dispatchBrowserEvent('address-saved', ['id' => $addressId]);

// V3
$this->dispatch('address-saved', id: $addressId);
```

A browser listener reads `event.detail.id` in both cases. See [Events](../../essentials/events.md#browser-listeners).

### Update URI follows the store base URL

`utils()->magewire()->getUpdateUri()` now starts with the path of the store's base URL. A store at the domain root still
posts to `/magewire/update`. A store with its code in the URL, such as `/de/`, or one installed in a subdirectory
posts to `/de/magewire/update`. Before 3.8.0, those stores redirected every update, and components stopped updating.

Code that hard-codes `/magewire/update` should read the value from `getUpdateUri()`. A subclass that overrides
`getUpdateUri()` and calls the parent now receives the prefixed path.

### Behavior fixes to check

- **Event targets.** `dispatch(...)->to('layout.block.name')`, `emitTo()`, and `emitToRefresh()` now target the
  component rendered by that layout block. Before 3.8.0, they failed the update with an error. A name that does not
  match Magento's layout name format throws `InvalidArgumentException`. See
  [Target one component](../../essentials/events.md#target-one-component).
- **Plugins on components.** A Magento plugin on a component class, or on one of its methods, no longer hides class or
  method attributes. A plugged component that silently lost `#[HandleBackwardsCompatibility(enabled: false)]`,
  `#[Lazy]`, or `#[On]` now behaves as its attributes declare. Retest those components.
- **Inherited BC attribute.** `#[HandleBackwardsCompatibility]` on a parent class now applies to its subclasses,
  including `enabled: false`. The nearest declaration in the class hierarchy wins.
- **Own view models.** A block that has its own `view_model` keeps it, even when it does not implement
  `MagewireViewModelInterface`. Before 3.8.0, this threw `InvalidArgumentException`. That block's template cannot reach Magewire's utilities through
  `view_model`. See [View Model & Utilities](../../essentials/view-model.md#how-it-gets-there).
- **Flash message types.** `make($message, FlashMessageType::Error)`, `dispatchErrorMessage()`,
  `dispatchWarningMessage()`, `dispatchSuccessMessage()`, and `dispatchMessage('error', ...)` now show the requested
  type. Before 3.8.0, they showed a notice. Remove any plugin that applied the type as a workaround.
- **CSP hashes.** On full-page-cacheable pages, Magewire now hashes an inline script exactly as it is rendered, so a
  browser enforcing CSP accepts it. Remove any workaround that allowed Magewire's inline scripts another way.
- **Compiled DI.** Runtime types are created through Magento's object manager, not a generated `...Factory` class.
  Pages that worked in developer mode and failed after `setup:di:compile` with a missing factory class now work.
- **Complex flash messages.** A complex Magento message, such as one from `addComplexSuccessMessage()`, rendered on a
  page with a Magewire component no longer causes a `TypeError` and an HTTP 500.

### V1 compatibility

These changes apply to every component, whether or not it has `#[HandleBackwardsCompatibility]`:

- `emit()`, `emitUp()`, `emitSelf()`, `emitTo()`, `emitToRefresh()`, and `emitToRefreshUp()` pass every extra argument
  to the listener, as V1 did. `emit('event', 'foo', 'bar')` calls the listener with `'foo'` and `'bar'`.
- `redirect($path, $params)` with an array as the second argument resolves a Magento route, or adds the parameters
  as a query to an absolute URL, as V1 did. It is deprecated: use [`redirectRoute()`](../../features/redirects.md#redirect-to-a-magento-route) in new code.
- `skipRender(false)` cancels an earlier `skipRender()` call. It is deprecated: decide whether to render before calling
  `skipRender()`.

See [Deprecated V1 helpers](../../essentials/backwards-compatibility.md#deprecated-v1-helpers).

### New, optional

- [`redirectRoute()`](../../features/redirects.md#redirect-to-a-magento-route) builds a redirect from a Magento route,
  route parameters, `_query`, `_fragment`, and `_secure`.

See Magewire's
[3.8.0 changelog](https://github.com/magewirephp/magewire/blob/3.8.0/CHANGELOG.md) and
[compatibility guide](https://github.com/magewirephp/magewire/blob/3.8.0/UPGRADING.md).

## 3.7.1 to 3.7.2

!!! danger "Security release"
    3.7.2 fixes
    [GHSA-64j9-rg74-hqc7](https://github.com/magewirephp/magewire/security/advisories/GHSA-64j9-rg74-hqc7) (High),
    which affects Magewire 3.0.0 through 3.7.1. Upgrade every environment, including production, staging,
    development, local, demo, and test installations.

### Update the package

For a project whose root constraints already permit 3.7.2:

```shell
composer update magewirephp/magewire:3.7.2 --with-all-dependencies
composer show magewirephp/magewire
```

Review the lockfile, test the application, and deploy with your normal Magento process. If a root-level constraint
pins an older release, raise it, for example to `^3.7.2`. Coming from 3.6 or earlier, also apply
[3.6 to 3.7](#36-to-37).

The current companion packages accept 3.7.2 without a new release: `magewirephp/magewire-hyva-theme` 3.1.2
requires `>=3.7`, `magewirephp/magewire-hyva-checkout` 3.1.1 requires `~3.7.1`, and `magewirephp/magewire-admin`
3.0.0 requires `^3.0`.

### Inherited methods are no longer browser actions

Every public method defined on your component class is callable from the browser, even when no template refers to
it. That is unchanged. Before 3.7.2, the browser could also call public methods inherited from Magewire's
`Component` and `Component\Form` classes and their traits. These are now rejected with `MethodNotFoundException`,
for example:

- `reset`, `fill`, `only`, `except`, and `pull`;
- `redirect` and `skipRender`;
- `validate` and `validateOnly`;
- `tap` and accessors such as `getName`.

A method whose name starts with `__` is not callable, wherever it is declared. Magewire handles its own `__dispatch`
and `__lazyLoad` calls separately.

A template that calls one of these directly, such as `wire:click="reset"` or `$wire.reset()`, stops working. Add a
public action that checks the request and calls the helper:

```php
class CheckoutForm extends \Magewirephp\Magewire\Component\Form
{
    public string $email = '';

    public function clearEmail(): void
    {
        $this->reset('email');
    }
}
```

Then call `wire:click="clearEmail"`. Re-declaring an inherited method, such as `public function reset(...$properties)`,
makes it browser-callable again, so only do that deliberately.

Public methods on your own base classes and traits stay callable unless their name is reserved.

### Event listener targets are checked

A listener that points at a method inherited from `Component` or `Component\Form`, such as `reset`, or at a lifecycle
hook, such as `mount` or `boot`, now throws `MethodNotFoundException` when its event is dispatched. This applies to
`$listeners`, `#[On]`, and the [`magewire:listeners`](../../features/layout-overrides.md#listeners) layout argument.
Point the listener at a public action instead. A listener whose method is not declared on the component, and
`$refresh`, still re-render without calling anything.

### Reserved method names

These names belong to the framework. The browser cannot call them, and they cannot be listener targets:

- `boot`, `booted`, `mount`, `exception`, `rendering`, `rendered`, and `placeholder`;
- any name starting with `hydrate`, `dehydrate`, `updating`, or `updated`;
- a trait hook name: one of `boot`, `initialize`, `mount`, `hydrate`, `updating`, `updated`, `rendering`,
  `rendered`, `dehydrate`, `exception`, `call`, or `booted`, followed by the basename of a trait the component uses,
  such as `callRequest` or `initializeView`.

Names are matched case-sensitively, so declare lifecycle hooks in the casing shown. Rename an application action that
collides with one of these names, for example a public `placeholder()` action on a non-lazy component.

### Lazy loading

The internal `__lazyLoad` call is only accepted while a [lazy](../../features/lazy-loading.md) placeholder loads its
component. Lazy components need no change.

### What to check

- Search templates and scripts for `wire:` directives and `$wire` calls that name an inherited helper.
- Check every `$listeners` entry, `#[On]` method, and `magewire:listeners` item for an inherited helper or a reserved
  name.
- Check that public actions do not use a reserved name.

See Magewire's
[compatibility guide](https://github.com/magewirephp/magewire/blob/3.7.2/UPGRADING.md#browser-callable-component-methods)
and [Security](../../advanced/security.md#browser-callable-methods).

## 3.6 to 3.7

### Update the packages together

| Package | Release for Magewire 3.7 |
|---|---|
| `magewirephp/magewire` | 3.7.2 (security release) |
| `magewirephp/magewire-hyva-theme` | 3.1.2 (requires `>=3.7`) |
| `magewirephp/magewire-hyva-checkout` | 3.1.1 (requires `~3.7.1`) |

The Hyvä Checkout package accepts any Hyvä theme package version, so require the theme package explicitly. See
[Companion package compatibility](../versioning.md#companion-package-compatibility).

```shell
composer require magewirephp/magewire:^3.7.2 magewirephp/magewire-hyva-theme:^3.1.2
bin/magento setup:upgrade
```

In production mode, also compile DI and deploy static content, which now includes Magewire's stylesheet.

### Core styles

- The inline `magewire.css` block is replaced by the `Magewirephp_Magewire::css/magewire.css` head asset. Layout
  instructions that reference the old block have no effect.
- Core templates no longer contain Tailwind classes. Theme CSS that targeted `relative`, `animate-bounce`, `sr-only`,
  `animate-spin`, or the old exception utilities must use the new `magewire-*` classes.
- The notifier's `activity-state` blocks were removed and a close button was added. Core no longer draws a spinner
  inside notifications.
- On wide screens, the notifier sits at the bottom start edge (3.7.1).

See [Core styles](../../theming/styles.md#upgrading-from-magewire-36) for the class mapping and tokens.

### Hyvä

- Run `bin/magento setup:upgrade` so Hyvä regenerates `app/etc/hyva-themes.json` without the core entry, then rebuild
  the theme with `npm run build`.
- Move overrides of the package's `--offset`, `--index`, and `--gap` properties to the core
  `--magewire-notifier-offset`, `--magewire-notifier-z-index`, and `--magewire-notifier-gap` tokens.

See [Tailwind](../../theming/tailwind.md#upgrading-from-package-311).

### Hyvä Checkout

- Since `magewirephp/magewire-hyva-checkout` 3.1.0, components without an attribute receive backwards compatibility
  when they render inside `hyva-checkout-main`. Add `#[HandleBackwardsCompatibility(enabled: false)]` to V3-native
  checkout components. See [Hyvä Checkout BC](../../theming/hyva-checkout-bc.md).
- Consecutive identical checkout flash messages are grouped with a count badge by default. Rebuild the Hyvä theme so
  the badge is styled, or turn the grouping off. See
  [Hyvä Checkout flash messages](../../theming/index.md#hyva-checkout-flash-messages).

### Loading indicator

Components that handle dispatched events now show a spinner when a request is slow. Review it on pages with event
listeners, and adjust or remove it as described in [Loading Indicator](../../features/loading-indicator.md).

### Service type sequences

`sequence` entries on Features, Mechanisms, and Containers are now enforced by item name. An existing entry can
reorder items, and setup fails with a `LogicException` on a cycle or when a `PERSISTENT` or `ALWAYS` item sequences
after a `LAZY` one. See [Ordering items](../../advanced/architecture/runtime.md#ordering-items).

### Behavior fixes to check

- A loader message that starts with `...`, such as `... Saved`, now shows nothing during the request instead of a
  "Message Unknown" notification.
- Dispatching an event that a component does not listen to now fails with `EventHandlerDoesNotExist` instead of a
  class-not-found error.

### New, optional

- [Layout overrides](../../features/layout-overrides.md): adjust listeners, loader messages, and component setup per
  layout block.
- The [UI workbench](../../theming/styles.md#preview-with-the-ui-workbench) at `/magewire/playwright/ui` renders the core
  UI outside production mode for styling work.

## 3.6.0 to 3.6.1

The Alpine runtime providers were renamed to `magewireRuntime` and `magewireRuntimeBindings`. The previous names still
work as deprecated aliases; update custom templates that reference them. See
[CSP Script Bootstrap](../../theming/csp-script-bootstrap.md#runtime-provider-names).
