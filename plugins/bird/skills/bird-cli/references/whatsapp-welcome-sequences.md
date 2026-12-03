# WhatsApp welcome sequences

A welcome sequence is what a person sees when they open a chat from a Click-to-WhatsApp ad: an optional greeting, plus exactly one way to reply — a message prefilled in their composer, or quick-reply ice breakers. The ad itself is set up in Meta Ads Manager, which lists each sequence under its `meta_sequence_id`. `bird whatsapp welcome-sequences` covers `create`, `list`, `get`, `update` and `delete`.

Branch on what they asked for:

- **Set up what an ad opens on** → _Create_ below.
- **See the sequences, or whether an ad uses one** → _Read_ below. Which ad uses a sequence shows only in Meta Ads Manager.
- **Change or remove a sequence** → _Update_ and _Delete_. Read _In use_ first.

## Create

Pick the account first: `bird whatsapp business-accounts list` returns each account's `waba`. Then:

```
bird whatsapp welcome-sequences create --waba <waba> --name "Driver sign-up" \
  --text "Hi! Thanks for your interest in driving with us." \
  --ice-breaker "What are your opening hours?" --ice-breaker "How do I sign up?"
```

Pass `--autofill-message "<text>"` instead of `--ice-breaker` for a prefilled message. One of the two is required, never both. `--name` is only for choosing the sequence in Ads Manager.

**Done when** the command returns a sequence with an `id` (`waw_…`) and a `meta_sequence_id`. Tell the person to choose it on the ad in Meta Ads Manager by that `meta_sequence_id`; Bird cannot attach it to an ad.

A `503` may mean WhatsApp created the sequence but Bird did not record it. The CLI retries a `503` on its own (`--max-retries`, default 2), and each retry can create another sequence, so run creates with `--max-retries 0`. After a `503`, do not re-run the create: Bird re-checks the account with WhatsApp on its next sync, usually within about ten minutes, so list again then.

## Read

`bird whatsapp welcome-sequences list` returns every account's sequences, newest first; `--waba <waba>` narrows to one account. `get <waw_…>` returns one. `used_in_ad` says whether an ad uses the sequence, as of `meta_synced_at`; it does not say which ad. To find the sequence a particular ad opens on, read the ad in Meta Ads Manager and match its `meta_sequence_id`. Changes made in Ads Manager, and ads starting or stopping, can take up to a day to show.

## Update

`update <waw_…>` changes only the fields passed; `--ice-breaker` replaces every quick reply. To switch reply mode, clear the old one in the same call: `--clear-autofill-message --ice-breaker …`, or `--clear-ice-breakers --autofill-message …`. `--text ""` removes the greeting.

A sequence created outside Bird with more than one message is refused with `422`. Change it where it was created, or create a new one.

## In use

WhatsApp refuses to change or delete a sequence an active ad uses: `409 E15106`. To change what the ad shows, create a new sequence and have the person choose it on the ad in Ads Manager. To delete it, the person first disconnects it from the ad there.

## Delete

`bird whatsapp welcome-sequences delete <waw_…> --yes`. No new ad can choose it afterwards. It cannot be undone.
