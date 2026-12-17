# Research a sending IP or range

Before the first paid read, use `--max-retries 0` or disable SDK retries. This stops Bird’s retry loop. The HTTP transport can still resend and incur another charge. If the user authorizes only one send, stop unless you can verify that the tool and transport cannot resend.

IP research is charged from the wallet and needs `competitive:read` and the workspace's company declared (`E24011`: follow [Declare the workspace's company](competitive-declaration.md)). It takes IPv4 only and counts no exploration day.

1. **Pick the read:** `bird email competitive explore ips get 13.110.210.245 --max-retries 0` reads one address with its domains and sample campaigns. For a range within one /24, `--last-block` is the last octet of the final address: `bird email competitive explore ip-ranges total get 13.110.210.0 --last-block 255 --max-retries 0` gives the range's total volume, and `bird email competitive explore ip-ranges ips list 13.110.210.0 --last-block 255 --max-retries 0` lists each address that had traffic. Each is one unit, and a range read is one unit for the whole range.
2. **Price it first:** `bird email competitive explore estimate --operation ip --ip 13.110.210.245` (or `--operation ip_range_total` or `ip_range_scan` with `--start-ip` and `--last-block`) is free and reads nothing from the panel. Report `price.gross_amount` and ask the user before spending more than 1 in the wallet currency; `no_price` means the read has no published price, so suggest contacting sales. `insufficient_funds` and `spend_cap_reached` in `blocked_by` mean the wallet needs topping up or an organization admin must raise the caller's cap.
3. **Run it** with the same `--from` and `--to` as the estimate.

The figures are whole-IP: on a shared ESP address they cover every sender, possibly including the workspace's own, whose domains are left out of `domains` and sample campaigns (`own_results_excluded`). A scan's per-address volumes do not add up to the range total. An empty scan or a zero total is a real, charged answer. Without `--refresh`, a matching saved answer replays free for 24 hours (`replayed`). Overlapping reads can both charge. After an uncertain response, retry only with approval for another possible charge. Pass `--refresh` only for newer figures.

`E24014` means the address, or an address in a range total, is one of the organization's dedicated IPs; choose a range without it, or use Inbox Insights for the workspace's own sending. `E24016` on a single address means the panel saw no mail from it in the window, even if it has before: widen the window. `E24013` means the window starts before the plan's history limit, and a 422 on `ip` or `start_ip` means the address is IPv6, private or reserved. A refusal with HTTP 402 is `E03000` (top up the wallet) or `E24007` (the spend cap).

Done when the figures, or the estimate and the user's decision, are reported to the user.
