# Redirects

{{ include("admonition/livewire-reference.md", reference_url="https://livewire.laravel.com/docs/3.x/redirecting") }}

A component action can send the browser to another URL by calling `$this->redirect()`. The redirect
happens after the action finishes; it's queued as an effect on the response and performed by the JS
runtime, so it works the same whether triggered on an initial render or a `wire:click` update.

## Redirecting from an action

```php
use Magewirephp\Magewire\Component;

class SaveAddress extends Component
{
    public function save(): void
    {
        // … persist the address …

        $this->redirect('/checkout/payment');
    }
}
```

Pass a complete URL or a path. To send the shopper to a Magento route, use `redirectRoute()`.

## Redirect to a Magento route

Since Magewire 3.8.0, `redirectRoute()` builds the URL with Magento's URL builder, as Livewire's `redirectRoute()`
does with a Laravel route:

```php
$this->redirectRoute('checkout/cart');

$this->redirectRoute('sales/order/view', ['order_id' => $orderId]);

$this->redirectRoute('checkout/cart', [
    '_query' => ['reason' => 'stock'],
    '_fragment' => 'items',
]);
```

The second argument takes the same route parameters as `UrlInterface::getUrl()`, including `_query`, `_fragment`,
and `_secure`. The full signature is:

```php
redirectRoute($name, $parameters = [], $absolute = true, $navigate = false)
```

With `$absolute` set to `false`, the redirect uses the URL's path, query, and fragment without the scheme and host.

### V1 redirect parameters

!!! warning "Deprecated"
    In V1, `redirect()` took route parameters as its second argument. Magewire 3.8.0 accepts that form again for every
    component, with or without [backwards compatibility](../essentials/backwards-compatibility.md). Use
    `redirectRoute()` in new code.

```php
// Deprecated: resolves the Magento route checkout/cart with a query.
$this->redirect('checkout/cart', ['_query' => ['reason' => 'stock']]);
```

When the second argument is an array:

- a path is resolved as a Magento route with those parameters;
- `/` resolves the store's default front route (`web/default/front`);
- an absolute URL without a query gets the array as its query string, and one with a query is used unchanged;
- a URL that starts with `www.` gets `https://`, or `http://` when a third argument is `false`.

A `null` second argument without a third argument, a boolean, or no second argument keeps Livewire's behavior.

## What happens under the hood

`redirect()` is provided by the `SupportRedirects` feature. It:

1. Stores the target URL on the component's data store.
2. On `dehydrate`, adds a `redirect` effect to the component's snapshot.
3. **Skips the re-render** by default: there's no point rendering a component you're navigating away
   from. (Controlled by the `livewire.render_on_redirect` config; off by default.)

The browser receives the `redirect` effect and performs the navigation.

!!! note "The `$navigate` argument"
    `redirect()` and `redirectRoute()` accept a `$navigate` argument that opts into SPA-style navigation. That
    pathway is **not ready for use in Magewire yet**: leave it `false` and let the browser perform a normal full
    navigation.

## Related

- [Actions](../essentials/actions.md): where redirects are typically triggered.
- [Lifecycle Hooks](../essentials/lifecycle-hooks.md): `dehydrate`, where the redirect effect is added.
