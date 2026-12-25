# Ria Money Transfer · Did my transfer go through?

**Product Manager, Omnichannel**

The app closed before confirmation. A sender sees a pending charge and calls support before risking a second payment.

[Open the demo](https://shalaka003.github.io/ria-transfer-recovery/) · [One-page brief](brief.pdf) · [Product context](https://help.riamoneytransfer.com/hc/en-us/articles/35892409351441-My-card-was-charged-but-my-transfer-wasn-t-confirmed)

![Transfer activity](preview.png)

## Try each scenario

- **Pending** • Please don’t send again. After verifying the sender, support checks this reference. Keep repeat submissions blocked until the order is resolved.
- **Confirmed** • Track the original transfer. The transfer service confirmed the order. Follow its progress in Activity.
- **Canceled** • Check the pending hold. The release request was submitted. Your bank may still show a hold. Contact support with this reference if you need help.

## The Ask

Approve a two-week sandbox replay of interrupted US card checkouts. Payments Operations would lead validation. Build approval stays separate.

A pending authorization alone cannot confirm a transfer. Only a matched order can establish success. A release request and a posted refund are separate events.

Payments Operations matches the original attempt to the transfer record. Replay delayed, duplicate and conflicting updates across devices. Keep unresolved states with support.

**Go / no-go** Require zero false confirmations, unauthorized disclosures or unsafe retry prompts. Advance to limited testing only if repeat attempts also fall against the existing flow. Stop on any safety failure.

**Outcome** Repeat attempts within 24 hours per interrupted checkout

At Wells Fargo, I built dashboards and APIs that helped reduce support tickets by 35%.

Independent proposal by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/). All examples and thresholds are illustrative. Open index.html locally. The [sandbox](sandbox.html) uses simulated inputs only.
