# Transfer receipt · Ria Money Transfer

**Give the sender a next step when confirmation disappears.** Before starting over, a sender can check for an existing transfer. A pending card charge alone cannot establish whether money moved.

[Open the interactive concept](https://shalaka003.github.io/ria-transfer-recovery/) · [One-page proposal](brief.pdf) · [Product reference](https://help.riamoneytransfer.com/hc/en-us/articles/35892409351441-My-card-was-charged-but-my-transfer-wasn-t-confirmed)

![Interactive preview of Transfer receipt](preview.png)

## Try both paths

Start in **Transfer help · Ref 8472**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| View receipt | A matching transfer exists. Track the original reference and avoid sending again. |
| Open a trace | Keep the original reference for support. A pending authorization still needs reconciliation. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

A card hold and a confirmed transfer are different events. Preserve a reference that the sender and support team can both use. Require an authoritative status before presenting another payment option.

## Pilot and rollback

**Primary measure** · Repeat sends after interrupted checkout

Replay interrupted checkouts in a sandbox. Compare duplicate attempts within 24 hours per interrupted checkout against the existing recovery flow. Stop for any false success, exposed details or unsafe retry. Restore the original support route.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Ria Money Transfer. No production connections, transactions or live writes.
