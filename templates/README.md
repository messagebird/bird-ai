# Bird business Bots

[AMB Booking Desk](grok-bot/amb-booking-desk/README.md) · [Email Support Desk](grok-bot/email-support/README.md)

Follow the [setup guide](https://bird.com/docs/ai/route-messages-to-an-agent#grok-bot). Each Bot uses one channel skill and [shared message safety](shared/message-safety.md). Configure these files manually in chat; automated import is not available yet. Before connecting live customer traffic or booking writes, configure durable reply records and exclusive processing as required by [shared message safety](shared/message-safety.md) rather than relying on chat memory alone.
