# Example: booking confirmation

This example shows the principles applied to one module. The domain is illustrative.

## Before

Three handlers each know the pricing rule, the email provider's types and the call order:

```ts
app.post("/bookings/:id/confirm", async (req, res) => {
  const booking = await db.booking.findUnique({ where: { id: req.params.id } });
  if (!booking || booking.status !== "held") return res.status(409).end();
  const total = booking.nights * booking.rate * (booking.promo ? 0.9 : 1);
  await db.booking.update({
    where: { id: booking.id },
    data: { status: "confirmed", total },
  });
  await sendgrid.send({
    to: booking.email,
    templateId: "d-123",
    dynamicTemplateData: { total },
  });
  await db.audit.create({
    data: { bookingId: booking.id, event: "confirmed" },
  });
  res.json({ total });
});
```

## After

One module owns the decision. The result type shows each outcome and each effect:

```ts
type ConfirmBookingResult =
  | {
      kind: "confirmed";
      bookingId: BookingId;
      total: Money;
      notification: "sent" | "queued-for-retry";
    }
  | { kind: "not-confirmable"; reason: "not-found" | "not-held" | "expired" };

type BookingConfirmation = {
  confirm: (input: {
    bookingId: BookingId;
    actor: Actor;
  }) => Promise<ConfirmBookingResult>;
};

export const createBookingConfirmation = (deps: {
  bookings: BookingStore;
  notifier: ConfirmationNotifier;
  clock: Clock;
}): BookingConfirmation => ({
  confirm: async ({ bookingId, actor }) => {
    // pricing, state change, audit and notify-with-retry live here
  },
});
```

The route translates HTTP and holds no policy:

```ts
app.post("/bookings/:id/confirm", async (req, res) => {
  const result = await confirmation.confirm({
    bookingId: req.params.id,
    actor: req.user,
  });
  if (result.kind === "confirmed") return res.json(result);
  return res.status(409).json(result);
});
```

## Why it has this shape

- `notification: "queued-for-retry"` is in the result. The email can fail without a failed booking, and callers can see it.
- The store, notifier and clock are set once, at construction.
- `ConfirmationNotifier` is a seam because SendGrid is a third-party provider. Its types stay in the adapter.
- `BookingStore` is not mocked. Tests run against a real local Postgres. Those tests cannot prove SendGrid outages, so the adapter has its own contract test.
- Tests go through `confirm`. Example: "a held booking with a promo confirms at 90% of the rate." Example: "an expired hold returns not-confirmable." No test calls a private helper.
- The migration moves one caller at a time to `confirm`, then deletes the old handler code and its tests.
