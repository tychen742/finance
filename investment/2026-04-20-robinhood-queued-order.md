# Robinhood "queued" sell order

Source: claude.ai chat "Understanding queued definition", started 2026-04-20
https://claude.ai/chat/1f71d606-3b68-4881-b6c8-248cec9b5faa

Only the first two exchanges are about investing. The rest of that chat is pytest and unit testing, and is not copied here.

---

**Me:** queued meaning... ?

**Claude:** "Queued" means your sell order has been **submitted and accepted**, but hasn't executed yet.

In this case, it's a **market sell** placed on Apr 20, 2026 (today) with "Good for day" as the time in force. A few reasons it might be sitting in queued status:

- The market hasn't opened yet, or it's outside trading hours
- There's a brief processing delay before it hits the exchange
- Robinhood is batching or routing the order

Once the market is open and the order routes through, it should fill at or near the current market price (~$97.02). Since it's "Good for day," if it doesn't execute by market close today, it will be automatically cancelled.

You can cancel it now via the "Cancel Order" link if you change your mind before it fills.

**Me:** will it be traded after hour?

**Claude:** No, a **market sell with "Good for day"** will **not** trade after hours.

- It only executes during **regular market hours** (9:30 AM – 4:00 PM ET)
- If it doesn't fill by 4:00 PM ET today, it gets **automatically cancelled**
- After-hours trading requires a separate **limit order** with extended hours enabled

Since today is April 20, 2026 (Monday), if the market is currently open, your order should fill shortly. If you submitted it outside of market hours, it'll execute when the market opens.
