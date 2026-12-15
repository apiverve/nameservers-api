# [Nameservers API](https://apiverve.com/marketplace/nameservers?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)

Nameservers queries authoritative DNS records for any domain to list its nameservers, IP addresses, and reverse DNS records. It detects multiple DNS providers, counts total nameservers, and identifies who runs each server.

The Nameservers API provides a simple, reliable way to integrate nameservers functionality into your applications. Built for developers who need production-ready nameservers capabilities without the complexity of building from scratch.

**[View API Details →](https://apiverve.com/marketplace/nameservers?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![API Status](https://img.shields.io/badge/Status-Active-green.svg)](https://apiverve.com/marketplace/nameservers?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
[![Method](https://img.shields.io/badge/Method-GET-blue.svg)](#)
[![Platform](https://img.shields.io/badge/Platform-Multi--Platform-orange.svg)](#installation)

**Available on:**
[![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white)](https://www.npmjs.com/package/@apiverve/nameservers)
[![NuGet](https://img.shields.io/badge/NuGet-004880?style=flat&logo=nuget&logoColor=white)](https://www.nuget.org/packages/APIVerve.API.Nameservers)
[![PyPI](https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=python&logoColor=white)](https://pypi.org/project/apiverve-nameservers/)
[![RubyGems](https://img.shields.io/badge/RubyGems-E9573F?style=flat&logo=rubygems&logoColor=white)](https://rubygems.org/gems/apiverve_nameservers)
[![Packagist](https://img.shields.io/badge/Packagist-F28D1A?style=flat&logo=packagist&logoColor=white)](https://packagist.org/packages/apiverve/nameservers)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)](#-go)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)](https://pub.dev/packages/apiverve_nameservers)
[![JitPack](https://img.shields.io/badge/JitPack-2E7D32?style=flat&logo=android&logoColor=white)](#-android-jitpack)

---

## Quick Start

### Using JavaScript

```javascript
async function callNameserversAPI() {
    try {
        const params = new URLSearchParams({
            domain: 'google.com'
        });

        const response = await fetch(`https://api.apiverve.com/v1/nameservers?${params}`, {
            method: 'GET',
            headers: {
                'x-api-key': 'YOUR_API_KEY_HERE'
            }
        });

        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.error('Error:', error);
    }
}

callNameserversAPI();
```

### Using cURL

```bash
curl -X GET "https://api.apiverve.com/v1/nameservers?domain=google.com" \
  -H "x-api-key: YOUR_API_KEY_HERE"
```

**Get your API key:** [https://apiverve.com](https://apiverve.com)

**📁 For more examples, see the [examples folder](./examples/)**

---

## Installation

Choose your preferred programming language:

### 📦 NPM (JavaScript/Node.js)

```bash
npm install @apiverve/nameservers
```

[**View NPM Package →**](https://www.npmjs.com/package/@apiverve/nameservers) | [**Package Code →**](./npm/)

---

### 🔷 NuGet (.NET/C#)

```bash
dotnet add package APIVerve.API.Nameservers
```

[**View NuGet Package →**](https://www.nuget.org/packages/APIVerve.API.Nameservers) | [**Package Code →**](./nuget/)

---

### 🐍 Python (PyPI)

```bash
pip install apiverve-nameservers
```

[**View PyPI Package →**](https://pypi.org/project/apiverve-nameservers/) | [**Package Code →**](./python/)

---

### 💎 Ruby (RubyGems)

```bash
gem install apiverve_nameservers
```

[**View RubyGems Package →**](https://rubygems.org/gems/apiverve_nameservers) | [**Package Code →**](./ruby/)

---

### 🐘 PHP (Packagist)

```bash
composer require apiverve/nameservers
```

[**View Packagist Package →**](https://packagist.org/packages/apiverve/nameservers) | [**Package Code →**](./php/)

---

### 🎯 Dart (pub.dev)

```bash
dart pub add apiverve_nameservers
```

[**View pub.dev Package →**](https://pub.dev/packages/apiverve_nameservers) | [**Package Code →**](./dart/)

---

### 🤖 Android (JitPack)

```gradle
implementation 'com.github.apiverve:nameservers-api:1.0.0'
```

[**Package Code →**](./android/)

---

### 🐹 Go

```bash
go get github.com/apiverve/nameservers-api/go
```

[**Package Code →**](./go/)

---

## Why Use This API?

| Feature | Benefit |
|---------|---------|
| **Multi-language SDKs** | Native packages for JavaScript, Python, C#, Go, and Android |
| **Simple Integration** | Single API key authentication, consistent response format |
| **Production Ready** | 99.9% uptime SLA, served from 24 global regions |
| **Comprehensive Docs** | Full examples, OpenAPI spec, and dedicated support |

---

## Documentation

- 🏠 **API Home:** [Nameservers API](https://apiverve.com/marketplace/nameservers?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 📚 **API Reference:** [docs.apiverve.com/ref/nameservers](https://docs.apiverve.com/ref/nameservers)
- 📖 **OpenAPI Spec:** [openapi.yaml](./openapi.yaml)
- 💡 **Examples:** [examples/](./examples/)

---

## What Can You Build?

The Nameservers API is commonly used for:

- **Web Applications** - Add nameservers features to your frontend or backend
- **Mobile Apps** - Native SDKs for Android development
- **Automation** - Integrate with n8n, Zapier, or custom workflows
- **SaaS Products** - Enhance your product with nameservers capabilities
- **Data Pipelines** - Process and analyze data at scale

---

## API Reference

### Authentication
All requests require an API key in the header:
```
x-api-key: YOUR_API_KEY_HERE
```

Get your API key: [https://apiverve.com](https://apiverve.com)

### Response Format

Every APIVerve endpoint returns the same envelope — check `status`, then read `data`:

```json
{
  "status": "ok",
  "error": null,
  "data": { ... }
}
```

### Example Response

A real response from the Nameservers API:

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "domain": "google.com",
    "nameserverCount": 4,
    "hasMultipleProviders": false,
    "nameservers": [
      {
        "nameserver": "ns3.google.com",
        "provider": "google",
        "providerName": "Google",
        "ipAddresses": [
          "216.239.36.10"
        ],
        "asn": "AS15169",
        "network": "GOOGLE - Google LLC",
        "reverseDns": "ns3.google.com",
        "owner": "google.com"
      },
      {
        "nameserver": "ns2.google.com",
        "provider": "google",
        "providerName": "Google",
        "ipAddresses": [
          "216.239.34.10"
        ],
        "asn": "AS15169",
        "network": "GOOGLE - Google LLC",
        "reverseDns": "ns2.google.com",
        "owner": "google.com"
      },
      {
        "nameserver": "ns4.google.com",
        "provider": "google",
        "providerName": "Google",
        "ipAddresses": [
          "216.239.38.10"
        ],
        "asn": "AS15169",
        "network": "GOOGLE - Google LLC",
        "reverseDns": "ns4.google.com",
        "owner": "google.com"
      },
      {
        "nameserver": "ns1.google.com",
        "provider": "google",
        "providerName": "Google",
        "ipAddresses": [
          "216.239.32.10"
        ],
        "asn": "AS15169",
        "network": "GOOGLE - Google LLC",
        "reverseDns": "ns1.google.com",
        "owner": "google.com"
      }
    ],
    "uniqueOwners": [
      "google.com"
    ],
    "uniqueProviders": [
      "google"
    ],
    "uniqueProviderNames": [
      "Google"
    ],
    "uniqueNetworks": [
      "GOOGLE - Google LLC"
    ],
    "zone": "google.com"
  }
}
```

---

## Support & Community

- 🏠 **API Home**: [Nameservers API](https://apiverve.com/marketplace/nameservers?utm_source&#x3D;github&amp;utm_medium&#x3D;referral&amp;utm_content&#x3D;readme)
- 💬 **Support**: [https://apiverve.com/contact](https://apiverve.com/contact)
- 🐛 **Issues**: [GitHub Issues](../../issues)
- 📖 **Documentation**: [https://docs.apiverve.com](https://docs.apiverve.com)
- 🌐 **Website**: [https://apiverve.com](https://apiverve.com)

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

For security concerns, please review our [Security Policy](SECURITY.md).

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

Built with ❤️ by [APIVerve](https://apiverve.com)

Copyright © 2026 APIVerve. All rights reserved.
