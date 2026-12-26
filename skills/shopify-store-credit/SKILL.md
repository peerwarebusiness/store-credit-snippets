---
name: shopify-store-credit
description: Use when writing or reviewing code that gives, takes back, refunds to, shows or adds up Shopify store credit (storeCreditAccountCredit, storeCreditAccountDebit, storeCreditAccounts, storeCreditRefund, customer.store_credit_account in Liquid), or when store credit was issued twice, ended a day early, or doesn't show at checkout.
---

# Shopify store credit

Every call to `storeCreditAccountCredit` adds new money to an account. Shopify removes no duplicates, so the caller has to know whether an earlier attempt worked.

## Never send the same credit twice

**`@idempotent` does not cover store credit.** Shopify says a mutation that supports the directive names it in its description. `storeCreditAccountCredit` and `storeCreditAccountDebit` don't (checked in 2026-07, 2026-10 and 2027-01). The directive still passes schema validation there, so the code looks safe and isn't.

Do this for every credit and debit, whatever runs it (queue, cron, script, button):

1. Save the start time before the call.
2. Save the transaction ID after it.
3. On a retry with a start time and no ID, look for the credit in Shopify first. Send it again only if it isn't there.

```ts
// Shopify's app libraries return a Response, other clients the parsed body.
async function run(admin, query, variables) {
  const res = await admin.graphql(query, { variables });
  const body = typeof res.json === "function" ? await res.json() : res;
  if (body.errors) throw new Error(JSON.stringify(body.errors));
  return body.data;
}

// store.load() returns { startedAt?, transactionId? } for this one credit.
// store.isUsed(id) says whether another credit of yours already has that transaction.
export async function giveCreditOnce(admin, store, { customerId, amount, currencyCode, expiresAt }) {
  const saved = await store.load();
  if (saved.transactionId) return saved.transactionId;

  if (saved.startedAt) {
    // Retry after at least a minute: a request you gave up on can still be running.
    const { customer } = await run(
      admin,
      `query CreditsSince($id: ID!, $filter: String!) {
        customer(id: $id) {
          storeCreditAccounts(first: 20) {
            nodes {
              transactions(first: 50, sortKey: CREATED_AT, reverse: true, query: $filter) {
                nodes {
                  ... on StoreCreditAccountCreditTransaction { id amount { amount currencyCode } }
                }
              }
            }
          }
        }
      }`,
      { id: customerId, filter: `type:credit created_at:>='${saved.startedAt}'` },
    );
    const found = customer.storeCreditAccounts.nodes
      .flatMap((account) => account.transactions.nodes)
      .filter((t) => t.amount.currencyCode === currencyCode && Number(t.amount.amount) === Number(amount));
    for (const { id } of found) {
      if (await store.isUsed(id)) continue;
      await store.save({ transactionId: id });
      return id;
    }
  } else {
    // A minute early, in case your clock and Shopify's differ.
    await store.save({ startedAt: new Date(Date.now() - 60_000).toISOString() });
  }

  // An error thrown here is unclear: retry, and the lookup above decides.
  const { storeCreditAccountCredit: result } = await run(
    admin,
    `mutation GiveCredit($id: ID!, $input: StoreCreditAccountCreditInput!) {
      storeCreditAccountCredit(id: $id, creditInput: $input) {
        storeCreditAccountTransaction { id }
        userErrors { field message code }
      }
    }`,
    { id: customerId, input: { creditAmount: { amount, currencyCode }, expiresAt, notify: true } },
  );
  if (result.userErrors.length) {
    // Shopify said no, so nothing was added. Show it; a retry gets the same answer.
    throw new Error(`Not credited: ${result.userErrors[0].code} ${result.userErrors[0].message}`);
  }
  await store.save({ transactionId: result.storeCreditAccountTransaction.id });
  return result.storeCreditAccountTransaction.id;
}
```

**Refunds are the opposite.** `refundCreate` supports `@idempotent(key: …)`, and from 2026-07 it requires it. Save the key with the refund and reuse it on a retry; Shopify remembers it for 24 hours. `returnCreate` and `returnProcess` accept a key from 2027-01.

## Quick reference

| Task | What to know |
|---|---|
| Access scopes | `write_store_credit_account_transactions` to credit and debit, `read_store_credit_accounts` for balances, `read_store_credit_account_transactions` for the lookup above, and `read_customers` or `read_companies` for the owner. |
| Who gets it | `id` takes a `Customer`, `CompanyLocation` or `StoreCreditAccount` ID. B2B credit belongs to the location, not the person. The account is created on the first credit. |
| Expiry | `expiresAt` is a moment. `2027-06-30` means 00:00 UTC, which is 8 pm on the 29th in New York. For "until the end of 30 June", send 23:59:59 of that day in `shop { ianaTimezone }`. |
| Email | `notify: true` sends Shopify's own email. |
| Currency | One account per currency. Checkout and the theme show only the balance in the customer's current currency. |
| Limits | `CREDIT_LIMIT_EXCEEDED` when a credit would take the account over its limit. |
| Merchant's note | `note` in the credit input from 2027-01, up to 5,000 characters; it can't be edited later. |
| Refund as credit | `refundCreate` with `refundMethods: [{ storeCreditRefund: { amount, expiresAt } }]`. A plain credit leaves the order unrefunded. |
| Total owed | No single field. Add up `storeCreditAccounts` over customers and company locations, or open the "Outstanding store credit balance" report in the admin. |
| Liquid | `customer.store_credit_account.balance` is in cents; use `money`. Without an account it is nil. |

## "It doesn't show at checkout"

Check in this order:

1. The customer is signed in to customer accounts (not the legacy ones), or pays with Shop Pay.
2. Their balance is in the currency they are paying in, and hasn't expired.
3. The order is on the online store, POS or the Shop app. Draft orders and edited orders can't use credit.
4. For B2B, the credit is on the company location they are buying for.

Sources: [idempotent requests](https://shopify.dev/docs/api/usage/idempotent-requests), [storeCreditAccountCredit](https://shopify.dev/docs/api/admin-graphql/latest/mutations/storeCreditAccountCredit), [store credit in the Help Center](https://help.shopify.com/en/manual/customers/store-credit).
