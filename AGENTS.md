# October Test Theme

This theme exercises October CMS features in the browser, and it is widely read as reference code. Code added here should be safe to copy, unless a comment starting with **Testing** labels it as a deliberate edge case.

## Setup

- The theme must be installed at `themes/test-theme`, because `theme.yaml` refers to its own files by that path.
- It needs the [Test plugin](https://github.com/octobercms/test-plugin) for the `kitchenSink` and `vueTester` components, the repeater configs and the Blog and Wiki blueprints. When one of those names is missing, check the plugin source before changing the theme.
- The landing page needs its own blueprints, which are installed with `php artisan theme:seed test-theme`.

## Conventions

- **Page links** use the page's file path under `pages/`, not its URL: `{{ 'tailor/blog/post'|page({ slug: post.slug }) }}`. An unknown name renders an empty link with no error, so search for the old name in every template when a page is moved or renamed.
- **Blueprint handles** match the plugin exactly, such as `Test\Blog`, `Test\Blog\Categories` and `Test\Wiki`. A wrong handle gives an empty list or a 404 page, not an error.
- **Blueprint UUIDs** under `seeds/blueprints` are unique across this theme, the Test plugin and the demo theme, since all three can be installed together. Generate a new UUID when copying a blueprint. Keep the UUID of a released blueprint, since its content tables are named after it.
- **New tests** go in the `pages/` directory for their area and get a button on `pages/index.htm`, which is the list of all tests.
- **Pages for other plugins** go in `pages/plugins`, named after the plugin. All other pages work with only the Test plugin installed.
- **Styles** are LESS files under `assets/less`, loaded by a `less[]` entry in the `[resources]` component and compiled by October CMS, so they have no build step.
- **Vendor assets** under `assets/vendor` are committed build output. After changing a source file listed in `webpack.mix.js`, run `npm run prod` and commit the result.

## Checking a Change

There is no test suite. Open each changed page on a site with the Test plugin installed, then follow the links on it. A 200 response is not enough, because empty links and empty lists also return 200.
