<div align="center">

<a href="https://orisell.com"><img src="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/banner.svg?raw=true" alt="Orisell Labs. Design the stores people buy from. Themes for Orisell, the store platform for sellers everywhere." width="100%"></a>

### [orisell.com](https://orisell.com) &nbsp;·&nbsp; [Sign in](https://admin.orisell.com) &nbsp;·&nbsp; [hello@orisell.com](mailto:hello@orisell.com)

</div>

## Hello, theme makers

**Orisell** is a store platform for sellers everywhere: products, orders, inventory, shipping, payments and a storefront that merchants edit in place, right on the page they are looking at. **Orisell Labs** is where the people who design those storefronts get their tools.

You write Orilet templates (HTML with a few tags), CSS and a little JavaScript. We handle the shop: cart, checkout, customer accounts, forms and security.

<div align="center">

<a href="https://github.com/Orisell-Labs/starter-theme"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/card-starter-dark.svg?raw=true"><img src="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/card-starter-light.svg?raw=true" alt="Starter theme: a complete theme to copy, change, zip and upload." width="260"></picture></a>
<a href="https://github.com/Orisell-Labs/theme-docs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/card-docs-dark.svg?raw=true"><img src="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/card-docs-light.svg?raw=true" alt="Theme docs: from your first tag to a published theme." width="260"></picture></a>
<a href="https://orisell.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/card-site-dark.svg?raw=true"><img src="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/card-site-light.svg?raw=true" alt="orisell.com: see what the platform does for sellers." width="260"></picture></a>

</div>

## A taste of it

**Orilet: Orisell Language for Expressive Templates**

Themes are written in Orilet, the Orisell template language, in `.ori` files: small, readable, and escaped by default.

```html
<ul class="products">
  {! for product in collections_by_handle["new-arrivals"].products | limit(4) !}
    <li>
      <a href="{! product | product_url !}">
        <img src="{! product.image | image_url(480, "webp") !}" alt="{! product.title !}">
        <h3>{! product.title !}</h3>
        <p>{! product.price | money !}</p>
      </a>
    </li>
  {! else !}
    <li>New things are on the way.</li>
  {! end !}
</ul>
```

**Editor setup:** treat `.ori` files as HTML ([how](https://github.com/Orisell-Labs/theme-docs/blob/main/docs/01-getting-started.md#editor-setup)). The VS Code extension for Orilet (`orisell.orilet`) is on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=orisell.orilet).

## From folder to storefront

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/steps-dark.svg?raw=true">
  <img src="https://github.com/Orisell-Labs/.github/blob/main/profile/assets/steps-light.svg?raw=true" alt="From folder to storefront: copy the starter, edit files or use the builder, zip the theme folder, upload and preview, publish when ready." width="100%">
</picture>

## Why it is a good place to build

| What you get | What it means for you |
|---|---|
| **A visual builder comes free** | Describe your settings in a schema and merchants can edit your sections on the page itself |
| **Safe by design** | Templates cannot run server code, and output is escaped automatically |
| **A linter in the editor** | Theme check flags mistakes, missing alt text, weak colour contrast and heavy assets |
| **Test stores** | Developer sandbox stores with demo data, where emails are captured and payments are pretend |
| **Command line tool** | [`@orisell/cli`](https://github.com/Orisell-Labs/cli) shows each save on your test store, without ZIP files |
| **Many languages** | Translation files and right-to-left support |

## Start in two steps

1. **Make a sandbox store** at [admin.orisell.com/developers](https://admin.orisell.com/developers).
2. **Copy the [starter theme](https://github.com/Orisell-Labs/starter-theme)** and follow the [tutorial](https://github.com/Orisell-Labs/theme-docs/blob/main/docs/14-tutorial.md).

<div align="center">

**Questions, ideas, something broken?** Write to [hello@orisell.com](mailto:hello@orisell.com).

<sub>Orisell is a company registered in Pakistan, building for sellers worldwide.<br>© Orisell. All rights reserved. Licence to be announced.</sub>

</div>
