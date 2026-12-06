# depage-redirector

**Decides how a published page is served.**

depage-redirector sits behind the `index.php` of a published site. It looks at
the request and decides what to do: serve an existing php page directly,
redirect to the closest matching page, or send the visitor to the index page.
It also picks the language by the browser preferences.

## Features

- **Language aware.** The languages of the site are known, and the first url
  part is taken as the language when it is one of them. Without a language in
  the url the browser `Accept-Language` header decides.
- **Serves php pages directly.** When the webserver routes all requests through
  `index.php`, a php page cannot be redirected to (that would loop). Instead
  the page is included in the current context.
- **Falls back to the closest page.** A request for a page that no longer
  exists redirects to the closest matching parent page, and finally to the
  index page.
- **Aliases.** Old urls can be mapped to new ones, either per language or from
  the site root.
- **Self contained.** It has no dependencies and no global state, so it can
  also be inlined into the generated `index.php`.

## Requirements

- **PHP >= 8.3**

## Installation

```sh
composer require depage/redirector
```

## Usage

The redirector is configured with the pages of the site, then asked what to do
with the current request:

```php
use Depage\Redirector\Redirector;

$redirector = new Redirector("https://example.com/");

$redirector
    ->setLanguages(["en", "de"])
    ->setPages(["/home.html", "/contact.html", "/contact/imprint.html"])
    ->setAliases(["/office.html" => "/contact.html"]);

$acceptLanguage = $_SERVER['HTTP_ACCEPT_LANGUAGE'] ?? '';

$replacementScript = $redirector->getReplacementScript($_SERVER['REQUEST_URI'], $acceptLanguage);

if (!empty($replacementScript)) {
    // serve the existing php page directly
    $redirector->loadReplacementScript($replacementScript);
} else {
    // redirect to the closest matching page
    $redirector->redirectToAlternativePage($_SERVER['REQUEST_URI'], $acceptLanguage);
}
```

The methods `getAlternativePage()` and `getIndexPage()` return a `Result` with
the target path and a flag whether it is only a fallback.

## Development

```sh
make test       # run the PHPUnit test suite
make cs         # check the code style
make compat     # check the PHP version compatibility
make doc        # generate the API documentation
```

## License (dual)

- GPL-2.0: <https://www.gnu.org/licenses/gpl-2.0.html>
- MIT: <https://opensource.org/licenses/MIT>
