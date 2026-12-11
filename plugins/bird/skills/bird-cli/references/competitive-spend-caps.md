# Cap Competitive Insights spending

A spend cap is a monthly ceiling, tax included and in the wallet currency, on one person's paid Competitive Insights requests in every workspace (`usr_…`) or on one API key's (`key_…`). It resets on the first of the month (UTC). Free reads and watched-brand rentals are outside caps. Setting or removing a cap requires `org:settings:write`, which organization admins hold.

- **Read caps:** `bird organization email-competitive spend-caps list` shows every cap with the spending counted against it this month: paid requests made while a cap applied, not spending from before it was set. Anyone not listed is not limited.
- **Set a cap:** inspect `bird organization email-competitive spend-caps set --help` and `--example`, then run `bird organization email-competitive spend-caps set <subject-id> --amount 50 --currency-code <wallet-currency> --dry-run` to check the request before sending it without `--dry-run`. The currency must be the organization's wallet currency. Obtain authorization first: a cap below the spending already counted against it refuses that subject's paid requests at once.
- **Remove a cap:** after authorization, run `bird organization email-competitive spend-caps delete <subject-id> --yes`. Removing a cap that is not set succeeds.

A request refused by a cap returns `E24007`. Done when the listed cap shows the intended limit, or no longer appears after removal. These commands inherit the output, retry and exit-code conventions in the Bird CLI skill.
