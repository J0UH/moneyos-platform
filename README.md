[← Profile](https://github.com/J0UH) · [Aryze](https://aryze.io) · [Follow a payment](https://aryze.io/platform)

# MoneyOS

MoneyOS is the financial backend we're building at [Aryze](https://aryze.io).

Say you're building an application where customers can fund an account from their bank, hold balances in several currencies, exchange money, receive stablecoins and withdraw to a bank account.

You could spend the next year integrating banks, payment providers, identity services, trading venues, wallets and blockchain networks. Then you'd have to work out how to keep all their records in agreement.

We've spent years building those connections. MoneyOS brings them together through one API.

## How we got here

I co-founded Aryze in 2017. Much of our early work was in smart contracts and digital money.

We worked on decentralised exchanges, liquidity pools, trading infrastructure and financial services running on blockchain networks. We built contracts for issuing and redeeming stablecoins, controlling supply, managing permissions and moving value across currencies and chains.

That work led us into banking. Issuing a digital euro is only part of the job. Someone has to receive the original euro, establish what backs the digital unit, account for it and pay it back when the holder redeems it.

Those responsibilities extend well beyond the smart contract. MoneyOS connects them.

## What an application can build on

| Capability | What it covers |
| --- | --- |
| Banking | Connected accounts, balances, statements, virtual IBANs, incoming payments and payouts |
| Pay by Bank | Account funding, payment links and checkout through open banking |
| On-ramps and off-ramps | Moving between bank money, stablecoins and other supported digital assets |
| Foreign exchange | Quotes, rates, fees and conversion between supported currencies |
| Digital Cash | Issuance, redemption and the controls around the supply of digital money |
| Programmable settlement | Multi-currency ledger accounts, reservations, transfers and exchanges |
| Wallets | Account creation, signing permissions and transaction execution |
| Identity and compliance | Customer and business verification, permissions, approvals and records |
| Operations | Payment status, statements, reconciliation, event feeds and webhooks |

We're also planning to bring card issuance into MoneyOS.

The combination available to an institution depends on its markets, permissions, providers and the services it wants to offer.

## Rethinking the stablecoin

A conventional token contract can tell you how many units an address holds.

When a bank looks at an account, it needs to know considerably more.

Imagine an account with €1,000 in it. The customer has requested a €250 withdrawal and the bank is processing the payout. How much can the customer spend?

€750.

That sounds obvious. Getting every system involved in the payment to agree on it is a large part of the engineering.

We've been developing a new smart-contract ledger around the way financial institutions actually work with money. It keeps balances by account and currency, distinguishes available money from reserved money, and records the settlement instructions behind those reservations.

The contract also governs who can initiate a movement, validate it, issue or retire units, execute an exchange and administer the currencies and their rules.

An application can ask for an account balance or request a withdrawal in terms its developers already understand. The ledger handles the underlying contract operations.

### What happens to the €250

One of our withdrawal routes works like this.

```mermaid
flowchart TD
    accTitle: Redeeming a balance through a bank payout
    accDescr: The ledger reserves the amount. A confirmed payout retires the units. A definitive refusal releases them. An uncertain outcome keeps the hold in place for reconciliation.
    request["Withdrawal request"] --> hold["Reserve the amount on the ledger"]
    hold --> payout["Approve and submit the bank payout"]
    payout --> result{"Payout status"}
    result -->|Settled| retire["Burn the reserved units"]
    result -->|Declined| release["Release the hold"]
    result -->|Unconfirmed| review["Keep the hold and reconcile"]
```

The interesting case is the one on the right. If the bank has received the instruction and we lose the connection before it answers, the money may already be on its way.

The €250 stays reserved while we establish what happened. Releasing it immediately could let the customer spend the same money twice.

That distinction between available, reserved and settled money is one of the reasons I wanted the ledger inside the smart contract.

## Moving money between currencies and chains

With [Digital Cash](https://aryze.io/products/digital-cash), an authorised issuer can create digital units against confirmed backing and retire them when they are redeemed.

For a supported currency conversion, the contract can burn euro units and issue pound units at the agreed rate in the same transaction. Both sides of the conversion succeed together.

That lets an issuer create the destination units when they're needed. It reduces the need to keep a supply of every currency waiting in a liquidity pool before anyone makes a payment.

We've also built technology for moving value between networks. The source units are burned, the transfer is verified and the destination network issues the corresponding units under the agreed permissions.

Each of these operations has its own settlement rules. The incoming bank payment, movement of backing, exchange of digital units and final credit to a bank account can happen at different times.

MoneyOS keeps the evidence for each step together.

[How currency conversion works](https://aryze.io/products/trading-fx) · [Backing and redemption](https://aryze.io/trust/reserves)

## How MoneyOS works underneath

The platform is written in C# and TypeScript. We use durable workflows to coordinate financial operations that can take anything from a fraction of a second to several days.

The API authenticates the caller, checks its permissions and starts the requested operation. A workflow coordinates the work, waits for approvals and confirmations, and decides what can happen next.

Individual services each own a specific capability. One prepares a ledger transaction and verifies its receipt. Another handles signing and submission. Others deal with bank accounts, identity checks, currency quotes or payouts.

Keeping those responsibilities separate makes it much easier to change a provider or introduce a new payment route without rewriting the rest of the system.

A few decisions have had an outsized effect on how well this works.

### A payment can outlive the process that started it

A customer can close the app. A bank can take hours to confirm a transfer. We can deploy a new version of the software in the meantime.

The workflow retains its progress and continues when the next piece of information arrives.

### A retry carries the identity of the original instruction

If an application loses its connection after submitting a withdrawal, it needs a safe way to find out what happened.

For operations that support idempotency, repeating the same instruction with the same key returns the existing operation. The application can pick up where it left off.

### We verify what actually happened

A successful submission tells us that a provider accepted an instruction.

For a smart-contract operation, we check the transaction receipt against the operation we prepared. For a bank payment, we follow the payment through the relevant bank confirmations.

The result is a payment history that operations and finance teams can reconcile against the underlying records.

## Building towards an EMI licence

I've spent a considerable amount of time working through what it takes to design and operate financial products under an Electronic Money Institution (EMI) licence.

It changes decisions you make very early in a product.

Take safeguarding. An institution needs to know how much it owes its customers, where the corresponding funds are held and how to reconcile those amounts. If customer funds are segregated, the accounting and payment architecture have to preserve that separation.

Governance affects the software just as directly. Who can change an exchange rate? Who can issue money? Can the person requesting a sensitive operation approve it as well? Can an auditor reconstruct the decision months later?

We've been designing the products, architecture and compliance controls around those requirements. That includes identity checks, separation of duties, approval processes, transaction records, reconciliation and the evidence needed for an audit.

The legal responsibilities remain with the entities authorised to carry out each activity. The issuer is responsible for the money it issues, its backing and its redemption terms.

Aryze ApS is a Danish technology company. It does not itself hold a banking, payment institution or EMI licence. Regulated activities are carried out by appropriately authorised clients or providers under the agreed arrangement.

[Licensing and responsibilities at Aryze](https://aryze.io/trust/licenses)

## Building financial applications with AI agents

I want a developer to be able to open an existing project and ask a coding agent something like this:

> Add a Pay by Bank option to the checkout. Show the customer when the payment is confirmed and give our finance team a daily reconciliation report.

Then:

> Let customers withdraw their balance to a verified bank account. Show them the fee before they confirm.

That's the experience we're working towards.

We've built a command-line client and an MCP interface alongside the API. An agent can discover the available operations, inspect their arguments and permissions, prepare a request, read structured results and wait for an operation to finish.

It can work in read-only mode. It can also prepare a payment for review without sending it. Access to operations that move money has to be explicitly enabled, and actions that require a person's approval still require that person.

A couple of prompts should be enough to get a useful integration under way. MoneyOS takes care of coordinating the financial systems underneath it.

## Explore the work

- [Follow a payment through MoneyOS](https://aryze.io/platform)
- [Pay by Bank](https://aryze.io/products/pay-by-bank)
- [Stablecoins and bank payments](https://aryze.io/products/walletless-settlement)
- [Digital Cash issuance and redemption](https://aryze.io/products/digital-cash)
- [Foreign exchange](https://aryze.io/products/trading-fx)
- [Open Banking Sandbox](https://sandbox-bank.aryze.io)

This is my account of the architecture and the engineering decisions behind MoneyOS. The implementation and operating details stay with Aryze. [About these pages](https://github.com/J0UH/J0UH/blob/main/ABOUT.md).

For MoneyOS and Aryze enquiries, [contact the team](https://aryze.io/contact) or email [info@aryze.io](mailto:info@aryze.io).
