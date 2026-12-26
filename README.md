# Ria Money Transfer — Did the transfer go through?

Work sample for **Product Manager, Omnichannel** by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/)

A sender sees a pending $401.99 charge after checkout closes. A second attempt could send money twice.

[Open the demo](https://shalaka003.github.io/ria-transfer-recovery/)  •  [Read the brief](brief.pdf)  •  [Try the sandbox](https://shalaka003.github.io/ria-transfer-recovery/sandbox.html)  •  [Product context](https://help.riamoneytransfer.com/hc/en-us/articles/35892409351441-My-card-was-charged-but-my-transfer-wasn-t-confirmed)

## Try it

Simulate a status check. Choose **Still unknown** and follow the support handoff. Compare a confirmed transfer with a canceled transfer whose card hold is still pending.

## Decision rule

Replay interrupted checkouts for two weeks. Require fewer repeat attempts within 24 hours per interrupted checkout and zero false confirmations, unsafe retry prompts or unauthorized disclosures.

---

Independent proposal with simulated examples. To run locally, open `index.html` in a browser.
