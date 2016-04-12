# Default Product Patterns

See [FATE#320199](https://fate.suse.com/320199) for more details.

## Currently Supported Use Cases

- Base product installation
- Addon product from media or from a registration server (SCC/SMT)

Both are handled the same way - the default patterns for the selected products are selected when the installation proposal is initialized. That means it does not matter where the selected product is the base product or it is from an addon.

*Note: The base product pattern is still selected using the `software` ➝ `default_patterns` value from the `control.xml` file. The addons still use the `PATTERNS` value from the `content` file. This should be unified
and only the `defaultpattern` provides should be used in all cases.*

## Not Supported Use Cases

- Base product upgrade (from a media)
- Upgrading a base product with addons (from a media)
- AutoYaST installation
- AutoYaST upgrade
- Adding addons from the registration server in an installed system