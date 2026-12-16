# Integration recipes

Pattern for every stack: (1) create the payment **on the server** with the brand key from configuration, (2) redirect the customer to `payment_url`, (3) on the return URL verify the payment with the invoice id, (4) also handle the webhook, because customers sometimes close the tab. Fulfil an order only when `status` is `COMPLETED` and the order, amount and `mode` match. Keep the order id in `metadata`.

Config names used below: `VIBEPAY_API_KEY` (TEST key while building, LIVE key in production), `VIBEPAY_WEBHOOK_SECRET` (`whsec_...`), base `https://payment.vibetool.org/api/v1`. Get the test key with the `get_api_keys` tool or in the panel under Developers & API. Never commit them.

## PHP

```php
function vibepay(string $method, string $path, array $body = []): array {
    $ch = curl_init('https://payment.vibetool.org/api/v1' . $path);
    curl_setopt_array($ch, [CURLOPT_RETURNTRANSFER => true, CURLOPT_TIMEOUT => 15, CURLOPT_CUSTOMREQUEST => $method,
        CURLOPT_HTTPHEADER => ['X-API-KEY: ' . getenv('VIBEPAY_API_KEY'), 'Content-Type: application/json'],
        CURLOPT_POSTFIELDS => $body ? json_encode($body) : null]);
    $res = json_decode((string) curl_exec($ch), true) ?: [];
    curl_close($ch);
    return $res;
}

// start: checkout.php
$res = vibepay('POST', '/checkout', ['amount' => $order['total'], 'full_name' => $order['name'], 'email' => $order['email'],
    'metadata' => ['order_id' => $order['id']],
    'redirect_url' => 'https://myshop.com/payment/return', 'cancel_url' => 'https://myshop.com/payment/cancel',
    'webhook_url' => 'https://myshop.com/payment/webhook']);
if (empty($res['status'])) { /* show $res['message'] */ }
header('Location: ' . $res['payment_url']); exit;

// return page: return.php
$p = vibepay('POST', '/verify', ['invoice_id' => $_GET['invoice_id'] ?? '']);
if (($p['status'] ?? '') === 'COMPLETED' && (int) $p['metadata']['order_id'] === $order['id']
    && (float) $p['amount'] >= $order['total'] && $p['mode'] === 'live') { markPaid($order, $p['transaction_id']); }
```

Webhook handler: verify the signature on the raw body (see `api-and-webhooks.md`), decode JSON, act on `event === 'payment.completed'`, answer `200`. Make `markPaid` idempotent.

## Laravel

Put the key in `.env` and `config/services.php` (`'vibepay' => ['key' => env('VIBEPAY_API_KEY'), 'secret' => env('VIBEPAY_WEBHOOK_SECRET')]`). Use `Http::withHeaders(['X-API-KEY' => config('services.vibepay.key')])->post('https://payment.vibetool.org/api/v1/checkout', [...])->json()`. Exclude the webhook route from CSRF (`->withoutMiddleware(VerifyCsrfToken::class)` or the `validateCsrfTokens(except: [...])` list). Verify the signature with `hash_equals('sha256='.hash_hmac('sha256', $request->getContent(), config('services.vibepay.secret')), $request->header('X-VibePay-Signature'))`. Do the order update in a transaction and skip it if the order is already paid.

## Node.js (Express)

```js
const api = 'https://payment.vibetool.org/api/v1';
const call = async (path, body) => (await fetch(api + path, { method: body ? 'POST' : 'GET',
  headers: { 'X-API-KEY': process.env.VIBEPAY_API_KEY, 'Content-Type': 'application/json' },
  body: body ? JSON.stringify(body) : undefined })).json();

app.post('/pay', async (req, res) => {
  const r = await call('/checkout', { amount: order.total, metadata: { order_id: order.id },
    redirect_url: 'https://myshop.com/payment/return', cancel_url: 'https://myshop.com/cart',
    webhook_url: 'https://myshop.com/payment/webhook' });
  if (!r.status) return res.status(502).send(r.message);
  res.redirect(r.payment_url);
});
app.get('/payment/return', async (req, res) => {
  const p = await call('/verify', { invoice_id: req.query.invoice_id });
  if (p.status === 'COMPLETED' && p.metadata.order_id === order.id && p.mode === 'live') { /* mark paid */ }
});
const crypto = require('crypto');
app.post('/payment/webhook', express.raw({ type: 'application/json' }), (req, res) => {   // raw body for the signature
  const expected = 'sha256=' + crypto.createHmac('sha256', process.env.VIBEPAY_WEBHOOK_SECRET).update(req.body).digest('hex');
  const got = req.get('X-VibePay-Signature') || '';
  if (got.length !== expected.length || !crypto.timingSafeEqual(Buffer.from(got), Buffer.from(expected))) return res.sendStatus(401);
  const event = JSON.parse(req.body.toString());
  res.sendStatus(200);   // then process event.event === 'payment.completed' idempotently
});
```

Next.js: do the same inside Route Handlers (`app/api/pay/route.ts`); read the webhook body with `await req.text()` before parsing.

## Python (Flask)

```python
import os, hmac, hashlib, requests
from flask import Flask, request, redirect, abort
API = 'https://payment.vibetool.org/api/v1'
H = {'X-API-KEY': os.environ['VIBEPAY_API_KEY']}

@app.post('/pay')
def pay():
    r = requests.post(API + '/checkout', headers=H, timeout=15, json={'amount': order.total,
        'metadata': {'order_id': order.id}, 'redirect_url': 'https://myshop.com/payment/return',
        'webhook_url': 'https://myshop.com/payment/webhook'}).json()
    if not r.get('status'): abort(502, r.get('message'))
    return redirect(r['payment_url'])

@app.post('/payment/webhook')
def webhook():
    raw = request.get_data()
    expected = 'sha256=' + hmac.new(os.environ['VIBEPAY_WEBHOOK_SECRET'].encode(), raw, hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, request.headers.get('X-VibePay-Signature', '')): abort(401)
    return '', 200
```

For Django use `request.body` for the raw bytes and `@csrf_exempt` on the webhook view.

## WordPress / WooCommerce

Do not write custom code. Download `vibepay-woocommerce.zip` from https://payment.vibetool.org/download, then in WordPress: Plugins, Add New, Upload Plugin, Activate. Open WooCommerce, Settings, Payments, VibePay: turn it on and paste the brand key (TEST first; the API base URL is pre-filled). Make sure the WordPress domain is one of the brand's domains (`update_brand` `domain` or `extra_domains`), or payments fail with `domain_not_allowed`. The plugin registers its own webhook and verifies the payment when the customer returns, so no webhook URL has to be set by hand. If the store currency is not BDT, set the plugin's exchange rate. Test with the TEST key and "Simulate success", then switch to the LIVE key.

## Other languages

Go, C#, Java and others: the same three calls (`POST /checkout`, `POST /verify`, webhook HMAC) with the language's HTTP client. See https://payment.vibetool.org/docs/other-languages.

## Moving from UddoktaPay

Keep the module; change its base URL to `https://payment.vibetool.org/api` and the API key to the brand key. See https://payment.vibetool.org/docs/migrate-uddoktapay.
