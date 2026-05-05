# 📚 OTPMurah.id API Examples

> Code examples & cURL snippets untuk integrasi [OTPMurah.id](https://otpmurah.id) REST API.
> Compatible dengan SMS-Activate protocol — works for PHP, Node.js, Python.

[![Website](https://img.shields.io/badge/Website-otpmurah.id-2a9d5b?style=flat-square)](https://otpmurah.id)
[![API Docs](https://img.shields.io/badge/API_Docs-Read-1d8348?style=flat-square)](https://otpmurah.id/api-docs)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

## 🚀 Quick Start

Sebelum pakai examples, daftar gratis di [otpmurah.id](https://otpmurah.id) untuk dapat API key.

### Authentication

Semua request butuh header:

```
X-API-Key: YOUR_API_KEY
```

Atau via Bearer token:

```
Authorization: Bearer YOUR_API_KEY
```

## 📦 Examples

### cURL — Cek Saldo

```bash
curl "https://otpmurah.id/api/?action=getBalance" \
  -H "X-API-Key: YOUR_API_KEY"
```

### cURL — Order WhatsApp Indonesia

```bash
curl -X POST "https://otpmurah.id/api/?action=getNumber" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d "service=wa&country=6&server=s2"
```

### cURL — Cek Status SMS

```bash
curl "https://otpmurah.id/api/?action=getStatus&id=ACTIVATION_ID" \
  -H "X-API-Key: YOUR_API_KEY"
```

### PHP

```php
<?php
$apiKey = 'YOUR_API_KEY';
$baseUrl = 'https://otpmurah.id/api/';

// Cek saldo
$ch = curl_init($baseUrl . '?action=getBalance');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER => ['X-API-Key: ' . $apiKey],
]);
$response = json_decode(curl_exec($ch), true);
echo "Saldo: Rp " . $response['data']['balance'];

// Order nomor WhatsApp
$ch = curl_init($baseUrl . '?action=getNumber');
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST => true,
    CURLOPT_POSTFIELDS => http_build_query([
        'service' => 'wa',
        'country' => 6,
        'server' => 's2',
    ]),
    CURLOPT_HTTPHEADER => ['X-API-Key: ' . $apiKey],
]);
$order = json_decode(curl_exec($ch), true);
echo "Phone: " . $order['data']['phone'];
echo "Activation ID: " . $order['data']['activation_id'];
```

### Node.js

```javascript
const apiKey = 'YOUR_API_KEY';
const baseUrl = 'https://otpmurah.id/api/';

// Cek saldo
const balanceRes = await fetch(`${baseUrl}?action=getBalance`, {
    headers: { 'X-API-Key': apiKey }
});
const balance = await balanceRes.json();
console.log(`Saldo: Rp ${balance.data.balance}`);

// Order WhatsApp
const orderRes = await fetch(`${baseUrl}?action=getNumber`, {
    method: 'POST',
    headers: {
        'X-API-Key': apiKey,
        'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: 'service=wa&country=6&server=s2'
});
const order = await orderRes.json();
console.log(`Phone: ${order.data.phone}`);

// Polling status sampai OTP masuk
async function pollOTP(activationId) {
    while (true) {
        const r = await fetch(`${baseUrl}?action=getStatus&id=${activationId}`, {
            headers: { 'X-API-Key': apiKey }
        });
        const status = await r.json();
        if (status.data.status === 'received') {
            console.log(`OTP: ${status.data.code}`);
            break;
        }
        await new Promise(r => setTimeout(r, 3000));
    }
}
```

### Python

```python
import requests
import time

API_KEY = 'YOUR_API_KEY'
BASE_URL = 'https://otpmurah.id/api/'
HEADERS = {'X-API-Key': API_KEY}

# Cek saldo
r = requests.get(BASE_URL, params={'action': 'getBalance'}, headers=HEADERS).json()
print(f"Saldo: Rp {r['data']['balance']}")

# Order WhatsApp
r = requests.post(BASE_URL,
    params={'action': 'getNumber'},
    data={'service': 'wa', 'country': 6, 'server': 's2'},
    headers=HEADERS
).json()
activation_id = r['data']['activation_id']
phone = r['data']['phone']
print(f"Phone: {phone}, ID: {activation_id}")

# Polling OTP
while True:
    r = requests.get(BASE_URL,
        params={'action': 'getStatus', 'id': activation_id},
        headers=HEADERS
    ).json()
    if r['data']['status'] == 'received':
        print(f"OTP: {r['data']['code']}")
        break
    time.sleep(3)
```

## 🌐 Server Selection

OTPMurah punya 2 server dengan harga & stok berbeda:

| Server | Code | Karakteristik |
|--------|------|---------------|
| Server Plus | `s2` | Pilihan utama · paling hemat (default) |
| Server Express | `s1` | Alternatif · respons cepat |

Kirim parameter `server=s1` atau `server=s2` di endpoint `getPrices`, `getAvailability`, dan `getNumber`.

## 📖 Full Documentation

Dokumentasi lengkap dengan semua endpoint, parameter, response format, dan rate limits ada di:

**👉 https://otpmurah.id/api-docs**

## 🤖 Telegram Bot

Mau order langsung dari Telegram tanpa coding? Pakai bot resmi:
**👉 [@otpmurahid_bot](https://t.me/otpmurahid_bot)**

## 💬 Support

- 🌐 Website: https://otpmurah.id
- 📖 API Docs: https://otpmurah.id/api-docs
- 🤖 Bot: https://t.me/otpmurahid_bot
- 👥 Group: https://t.me/OTPMurahOfficial
- 💬 Admin: https://t.me/otpmurahid

## 📄 License

MIT License — feel free to use, modify, and distribute.
