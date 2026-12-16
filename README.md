## Blaz Dakic · Shopify developer · BH Labs Global

White-label Shopify development for agencies: your design, built as clean Online Store 2.0 sections your clients can edit themselves. I also build stores directly for DTC brands.

### For agencies

- Your brand only, NDA before the brief, and I never contact your clients
- I work inside your tools (Slack, ClickUp, Jira, GitHub) with collaborator access
- Theme builds and custom Liquid sections from your Figma, WooCommerce to Shopify migrations, speed fixes, overflow tasks
- Not sure yet? Start with one pilot task from your backlog: [how it works](https://bhlabsglobal.com/agencies/)

### How I write code

- Simple and readable: Liquid first, a little vanilla JS, no build step in my own code. In your project I follow your stack and conventions.
- Native Shopify features first, apps second, custom code last
- Native HTML, keyboard tested, no layout shift, and honest notes on what is and isn't tested (see shopify-sections below)

### Public repos

Client work is private (the code belongs to the client), so most of my activity is in private repositories. The public repos are standalone examples you can use in your own projects:

- [shopify-sections](https://github.com/bhlabsglobal/shopify-sections): five sections for Horizon and Dawn. They are a product buy box (packs with savings, subscriptions, an add-on), feature callouts, product cards with quick add, a comparison table from product metafields, and an FAQ. Each one has a Figma design and is live on the [demo store](https://bh-labs-demo.myshopify.com) (password in the repo README), and Theme Check runs on every push to `main` and every pull request.
- [store-speed-check](https://github.com/bhlabsglobal/store-speed-check): a mobile speed test for Shopify stores. It runs Lighthouse several times and explains the median run in plain language, with fixes that apply to Shopify themes and a breakdown of where the page weight comes from (theme, apps, Shopify's own scripts). Node, no dependencies.
- [woo-to-shopify-redirects](https://github.com/bhlabsglobal/woo-to-shopify-redirects): for WooCommerce to Shopify migrations. It turns the old store's URLs into a Shopify redirect import file and puts doubtful matches (shared names, numbered duplicates, drafts) in a separate file to review. It works best with WooCommerce's real slugs; the README says what can go wrong without them. Shopify's redirect behaviour is tested on a development store and documented. Node, no dependencies.

### Recent builds

[Umoku Kitchen](https://umokukitchen.com) (store built from zero, custom sections, US and UK markets) · [Mindimals](https://mindimals.com) (store built from zero, bundle offers, digital delivery)

### Contact

[blaz@bhlabsglobal.com](mailto:blaz@bhlabsglobal.com) · [bhlabsglobal.com](https://bhlabsglobal.com) · [LinkedIn](https://www.linkedin.com/in/blaz-dakic) · [Book a 20-min call](https://calendly.com/blaz-bhlabsglobal/intro)

EU-based (CET), replies within one working day · Shopify Partner
