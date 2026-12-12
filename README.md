# Awesome Nordics Peppol & EHF 3.0 E-Invoicing (2026)

[![Live Edge API](https://img.shields.io/badge/Live_API-compliance.bltech.tech-0a7ea4)](https://compliance.bltech.tech/docs/api)
[![Norway EHF 3.0](https://img.shields.io/badge/Norway-EHF_3.0_%2F_ELMA_0192-ba0c2f)](https://compliance.bltech.tech/no/ehf-3-0-validator-peppol)
[![Sweden Peppol BIS 3.0](https://img.shields.io/badge/Sweden-Peppol_BIS_3.0_%2F_0007-006aa7)](https://compliance.bltech.tech/se/peppol-bis-3-faktura-validator)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-v2.23.0-111827)](https://compliance.bltech.tech/docs/mcp)

A curated engineering reference for **Nordic EN 16931 / Peppol BIS Billing 3.0** B2B & B2G e-invoicing across **Norway (`EHF 3.0` / `ELMA` `0192`)**, **Sweden (`DIGG` / `SFTI` `0007`)**, **Finland (`TIEKE` / `OVT` `0037` / `Finvoice 3.0`)**, and **Denmark (`NemHandel` / `OIOUBL` `0184`)**.

## Nordic E-Invoicing Matrix (2026)

| Country | Primary Standard | Peppol ISO 6523 ICD | Tax / Org ID Rules | Free Interactive Tool |
| :--- | :--- | :--- | :--- | :--- |
| **Norway (NO)** | **EHF 3.0** (`Peppol BIS 3.0` UBL 2.1) | `0192:<9-digit OrgNr>` (ELMA) | 9-digit Brønnøysundregistrene Mod-11 + `NO<orgnr>MVA` + `Foretaksregisteret` | [Norway EHF 3.0 Generator & ELMA Lookup](https://compliance.bltech.tech/no/ehf-3-0-validator-peppol) |
| **Sweden (SE)** | **Peppol BIS Billing 3.0** (DIGG / SFTI) | `0007:<10-digit OrgNr>` · `9955:se<VAT>` | 10-digit Organisationsnummer (Luhn) + `SE<orgnr>01` | [Sweden Peppol BIS 3.0 Generator & Lookup](https://compliance.bltech.tech/se/peppol-bis-3-faktura-validator) |
| **Finland (FI)** | **Peppol BIS 3.0** & **Finvoice 3.0** | `0037:<OVT>` · `0212:<Y-tunnus>` | 8-digit `FI` VAT (Mod-11) + statutory B2B e-invoice right | [Interactive Live API Runner (28 Endpoints)](https://compliance.bltech.tech/docs/api) |
| **Denmark (DK)** | **Peppol BIS 3.0** & **OIOUBL 2.1** (NemHandel) | `0184:<8-digit CVR>` | 8-digit CVR Mod-11 + mandatory digital bookkeeping (`Bogføringsloven`) | [Pan-EU 2026 Readiness Checker](https://compliance.bltech.tech/tools/einvoice-readiness-2026) |

## Official Specifications & Authorities

- **Norway (DFØ / Anskaffelser)**: [EHF Billing 3.0 Specification](https://anskaffelser.dev/postaward/g3/) & [ELMA Peppol Registry](https://hotell.difi.no/)
- **Sweden (DIGG / SFTI)**: [Peppol BIS Billing 3.0 (SFTI)](https://sfti.se/)
- **Finland (TIEKE / Vero)**: [TIEKE Electronic Invoicing Address Registry](https://verkkolaskuosoite.fi/)
- **Denmark (Erhvervsstyrelsen)**: [NemHandel & OIOUBL Documentation](https://nemhandel.dk/)
- **OpenPeppol**: [OpenPeppol Directory](https://directory.peppol.eu/) & [Peppol BIS Billing 3.0](https://docs.peppol.eu/poacc/billing/3.0/)

## Instant Zero-Dependency API Snippets (`compliance.bltech.tech`)

Free stateless Edge Sandbox (no signup, zero data retention, ~10 ms Cloudflare Workers, signed SHA-256 receipts):

### 1. Generate Valid Norwegian EHF 3.0 XML (`0192` + `NO...MVA` + `Foretaksregisteret`)
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/generate/facturx-xml \
  -H "Content-Type: application/json" \
  -d '{
    "format": "ehf",
    "invoice_number": "NO-2026-0192",
    "issue_date": "2026-12-12",
    "currency": "NOK",
    "seller": { "name": "Nordic Cloud AS", "orgnr": "995525828", "country": "NO" },
    "buyer": { "name": "Oslo Kommune Demo", "orgnr": "958935420", "country": "NO" },
    "lines": [{ "description": "B2B SaaS API License", "quantity": 1, "unit_price": 10000, "vat_rate": 25 }]
  }'
```

### 2. Generate Valid Swedish Peppol BIS 3.0 XML (`0007` Luhn + `SE...01`)
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/generate/facturx-xml \
  -H "Content-Type: application/json" \
  -d '{
    "format": "ubl",
    "invoice_number": "SE-2026-0007",
    "issue_date": "2026-12-12",
    "currency": "SEK",
    "seller": { "name": "Nordic Tech AB", "orgnr": "5567037485", "country": "SE" },
    "buyer": { "name": "Stockholms Stad Demo", "orgnr": "2120000142", "country": "SE" },
    "lines": [{ "description": "B2B API License", "quantity": 1, "unit_price": 12000, "vat_rate": 25 }]
  }'
```

### 3. Live ELMA / OpenPeppol Participant Lookup (`0192`, `0007`, `0037`, `0184`)
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/verify/peppol \
  -H "Content-Type: application/json" \
  -d '{"participant_id": "0192:995525828"}'
```

### 4. Convert Stripe / Paddle / Polar Webhooks -> Norwegian EHF 3.0 or Hybrid Factur-X PDF/A-3B
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/convert/stripe-to-facturx \
  -H "Content-Type: application/json" \
  -d '{"target_format":"ehf","seller":{"name":"Nordic Cloud AS","orgnr":"995525828","country":"NO"},"stripe_invoice":{"id":"in_no_01","number":"NO-2026-01","currency":"nok","created":1765500000,"customer_name":"Oslo Buyer AS","customer_address":{"country":"NO"},"customer_tax_ids":[{"type":"no_vat","value":"NO958935420MVA"}],"lines":{"data":[{"description":"API Plan","quantity":1,"amount":100000}]},"subtotal_excluding_tax":100000,"total_excluding_tax":100000,"tax":25000,"total":125000}}'
```

## Remote MCP Server (27 Read-Only Tools for AI Agents)

Connect Claude Code, OpenAI Codex, Cursor, Windsurf, or Gemini CLI directly to the stateless Streamable HTTP MCP server (`https://compliance.bltech.tech/mcp`):
- **[Denmark NemHandel & Peppol BIS 3.0 API (`0184` CVR Mod-11)](https://compliance.bltech.tech/dk/nemhandel-cvr-peppol-api)** — Interactive Danish EN 16931 / NemHandel XML generator (`DKK`, 25% moms) & live OpenPeppol `0184` lookup.
- **[Finland Verkkolasku / Finvoice & Peppol BIS 3.0 API (`0037` OVT, 25.5% ALV)](https://compliance.bltech.tech/fi/finvoice-peppol-ovt-api)** — Interactive Finnish OVT `0037` Mod-11 generator (`EUR`, 25.5% ALV) & live OpenPeppol `0037` lookup.
- Docs & Interactive Runner: [https://compliance.bltech.tech/docs/api](https://compliance.bltech.tech/docs/api)
- Remote MCP & SDK Kits: [usernamap/eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp)
- Production Plans (Free Sandbox -> 9 €/mo Indie -> 19 € 5k Pack -> 29 €/mo Starter): [https://compliance.bltech.tech/pricing](https://compliance.bltech.tech/pricing)

## Related European E-Invoicing Hubs

- [awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026)
- [awesome-stripe-eu-einvoicing-2026](https://github.com/usernamap/awesome-stripe-eu-einvoicing-2026)
- [awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026)
- [awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026)
- [awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026)
- [awesome-iso20022-sepa-xml](https://github.com/usernamap/awesome-iso20022-sepa-xml)
