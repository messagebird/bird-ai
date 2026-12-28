# Purchase eSIM packages in a batch

Follow [authentication](authenticate.md) and the offer selection steps in [Purchase an eSIM package](esim-purchase.md). This operation buys 1 to 20 one-time packages for new or existing eSIMs in Bird.com. New purchases and top-ups can share a batch. Automatic renewal uses individual orders.

1. For a top-up, read `bird esim compatible-offers <esim-id>` and select an offer for that profile. Read checkout options for each selected offer. Show the buyer the quantity, destination, allowance, validity and quoted prices in the published currency. Tax and available funds are checked again when charging.
2. Inspect `bird esim orders batches create --example`. Prepare an `orders` array with one entry per package, including the accepted `offer_id`, `offer_revision` and `expected_price`. Set `esim_id` for a top-up and omit it for a new profile. Include `acknowledge_shortened_validity` when the buyer accepts a shortened service period. Omit `subscriber_id` on a top-up; supplying it rejects the batch. Names and tags apply only to new profiles and are ignored on top-ups. Metadata belongs to each purchase and does not change an existing profile.
3. Preview with `--body-file batch.json --dry-run`. Submit with one stable `--idempotency-key` for the whole purchase and follow the single browser confirmation link. Do not call the individual purchase command in a loop.
4. Save the batch ID. Read `bird esim orders batches get <batch-id>` to follow each order. Acceptance creates the orders together, but billing and provisioning outcomes are independent. If the create response is lost, retry the same unchanged request with the same key.
5. Report completed, failed and waiting orders separately. For an order waiting for funds, use its funding guidance. For a completed new-eSIM order, [deliver installation details](esim-delivery.md) to the intended traveler when authorized. A new key buys additional packages, including when a previous order failed.

Done when the buyer knows each order's outcome and any funding or installation step still needed. Keep the batch ID for follow-up.
