# dekont

**Your webhook handler works when every event arrives once and in order. Payment providers promise neither.**

> **Status: planned.** There is no code here yet. This page is the design I am going to build against.

dekont will be a command line tool that plays a badly behaved payment provider against your own webhook endpoint, then checks what your system believes happened. *Dekont* is Turkish for a bank receipt.

## The question it answers

A customer pays 100 once. Whatever happens on the wire after that, is the order paid exactly once, for exactly 100?

## What it will send

| Case | What goes wrong on the wire | What a correct handler does |
| --- | --- | --- |
| Duplicate | The same event is delivered twice, minutes apart | Accepts both, applies one |
| Race | The same event is delivered many times at once | Applies one, even with several instances running |
| Reorder | The refund arrives before the payment it refunds | Ends in the same state as the right order |
| Replay | A correctly signed event from last week comes back | Rejects it, because the signature covers a timestamp |
| Edited body | The amount changes, the old signature stays | Rejects it |
| No signature | The header is missing or empty | Rejects it |
| Wrong amount | The event is genuine, but paid less than the order costs | Does not mark the order as paid |
| Slow answer | The connection drops after your commit, before your 200 | Survives the retry |

## How it decides

A 200 proves nothing: a handler can answer politely and still ship the order twice. So dekont does not judge the response alone. You give it one read-only command or URL that reports the state of an order, and it compares that state before and after each case.

Planned usage:

```sh
dekont run --target http://localhost:3000/webhooks/pay --state "npm run -s order-state"
```

## Safety

- It targets `localhost` by default.
- For any other host it first asks for a token file served from that host, so it only runs against systems you control.
- It never contacts a payment provider and never needs a live key. Events are signed with a test secret you choose.

## Milestones

1. **Sender.** Build, sign and deliver events in a generic HMAC format. Duplicate, edited body and no signature.
2. **State check.** Compare order state around each case and print a readable report.
3. **Time and order.** Race, reorder, replay and slow answer.
4. **Provider formats.** Adapters for the signature schemes of real providers, starting with Stripe.
5. **CI.** A stable exit code and a machine-readable report.

The first release is done when a deliberately broken sample shop fails every case and its fixed twin passes them all. Both shops will live in this repository.

## Stack

TypeScript on Node.js, with no runtime dependencies if that stays reasonable.

## Türkçe

dekont, ödeme webhook'larını sınayan bir komut satırı aracı olacak. Aynı bildirimi iki kez, aynı anda, yanlış sırayla ya da tutarı değiştirilmiş hâlde gönderecek, ardından siparişin gerçekten bir kez ve doğru tutarla ödenmiş sayılıp sayılmadığına bakacak. Henüz kod yok, bu sayfa tasarımı anlatıyor.

[Yunus Emre Durak](https://yunusemredurak.com.tr)
