# Shopify store credit snippets

Theme code and Admin API examples for Shopify's own store credit. Copy what you need: no app, no scripts, MIT licence.

| File | What it does |
|---|---|
| [`sections/store-credit-balance.liquid`](sections/store-credit-balance.liquid) | A theme section that shows signed-in customers their balance and asks everyone else to log in. 19 languages. |
| [`snippets/store-credit-balance.liquid`](snippets/store-credit-balance.liquid) | The balance in one line, for your own templates. |
| [`graphql/issue.graphql`](graphql/issue.graphql) | Give credit to a customer or a B2B company location, with an expiry date and Shopify's email. |
| [`graphql/debit.graphql`](graphql/debit.graphql) | Take credit back. |
| [`graphql/customer-balance.graphql`](graphql/customer-balance.graphql) | One customer's balances and latest transactions. |
| [`graphql/outstanding.graphql`](graphql/outstanding.graphql) | Page through every customer to add up what the store owes. |
| [`skills/shopify-store-credit`](skills/shopify-store-credit/SKILL.md) | A skill for AI coding agents such as Claude Code, Cursor and Codex, with a tested way to retry without paying twice. |

## Show the balance in a theme

1. In the Shopify admin, go to **Online Store > Themes**, open the menu next to your theme and choose **Edit code**.
2. Under **Sections**, add a file called `store-credit-balance.liquid` and paste in [the section](sections/store-credit-balance.liquid). Keep that name: the translations depend on it.
3. Go back to **Customize**, open a page such as the cart, click **Add section** and pick **Store credit balance**.

You see a sample balance in the editor. On the store, only signed-in customers with credit see an amount.

Theme Check reports `TranslationKeyExists` for this section. The texts are in the section's own `locales`, as [Shopify documents](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema#locales), and they work, so you can ignore it.

In your own templates, add [the snippet](snippets/store-credit-balance.liquid) and write `{% render 'store-credit-balance' %}`.

## Use it with an AI coding agent

```
npx skills add peerwarebusiness/shopify-store-credit-snippets
```

It adds the `shopify-store-credit` skill to your project. Agents often reach for `@idempotent` to make store credit safe to retry, and Shopify doesn't support it there. The skill gives them a way that works.

## Things that catch people out

**An expiry date is a moment, not a day.** `expiresAt: "2027-06-30"` ends the credit at 00:00 UTC on 30 June, which is 8 pm on the 29th in New York. If the customer should have all of 30 June, send the end of that day in the store's time zone: `2027-07-01T03:59:59Z`. The time zone is `shop { ianaTimezone }`.

**A retry can pay twice.** `@idempotent` passes validation on the credit and debit mutations, but Shopify doesn't list them as supporting it (checked up to API version 2027-01). If a request times out, look for the credit in the account's latest transactions before you send it again. [Tested example](skills/shopify-store-credit/SKILL.md#never-send-the-same-credit-twice).

**One account per currency.** At checkout a customer can only use credit in the currency they are paying in, and the theme shows only that balance.

**The balance in Liquid is in cents.** Always use the `money` filter.

**Customers have to sign in**, or use Shop Pay, to spend store credit. It needs [customer accounts](https://help.shopify.com/en/manual/customers/store-credit), not the legacy ones.

**B2B credit sits on the company location**, not on the person. Pass the `CompanyLocation` ID.

**Refunds have their own route.** To give a refund as store credit, use `refundCreate` with `refundMethods: [{ storeCreditRefund: { … } }]`, so the order shows the refund. From API version 2026-07 it needs an `@idempotent` key. A plain credit leaves the order as it was.

**There is a limit per customer.** The API answers `CREDIT_LIMIT_EXCEEDED` when a credit would go over it.

**No single field holds what the store owes in total.** Add up customers and company locations, or open the **Outstanding store credit balance** report in the admin.

## Reference

- [`store_credit_account` in Liquid](https://shopify.dev/docs/api/liquid/objects/store_credit_account)
- [`storeCreditAccountCredit`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/storeCreditAccountCredit) and [`storeCreditAccountDebit`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/storeCreditAccountDebit)
- [Store credit in the Shopify Help Center](https://help.shopify.com/en/manual/customers/store-credit)

The queries are checked against API versions 2026-07, 2026-10 and 2027-01. If something here is wrong or out of date, please open an issue.

## Who made this

[Peerware](https://peerware-credit-kit.vercel.app/). We also make [CreditKit](https://apps.shopify.com/creditkit?utm_source=github&utm_medium=readme&utm_campaign=free-tools), a Shopify app that gives store credit to many customers at once from a CSV, with a preview and an undo button. You don't need it for anything on this page. Neither is affiliated with Shopify.
