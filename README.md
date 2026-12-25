# Awesome-Instant-Payout-Infrastructure

# Top Instant Payout Infrastructure Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Real-Time Disbursements (RTP/FedNow/UPI/IMPS/SEPA Instant), Push-to-Card Rails, Double-Entry Ledger Cores, Payment Orchestration & Cross-Border Payout Protocols*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Instant Payout Infrastructure**. These systems orchestrate real-time fund disbursements to gig workers, marketplace sellers, creators, vendors, and global contractors—connecting to FedNow, RTP, Visa Direct / Mastercard Send push-to-card rails, UPI / IMPS, SEPA Instant, Pix, and Interledger networks while automating KYC/KYB verification, W-8/W-9/TDS tax compliance, double-entry wallet ledgers, and multi-rail failover routing.

**Examples** include Stripe Instant Payouts (Stripe Connect), Trolley, Hyperwallet (PayPal), Tipalti, Astra, Dwolla, TabaPay, Moov, Wise Platform, and Payoneer (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-throughput double-entry financial ledgers (`TigerBeetle`, `Blnk`, `Formance Ledger`, `Apache Fineract`), open-source payment switches and orchestration routers (`Hyperswitch`, `Juspay Euler`, `Kill Bill`), real-time banking & ISO 20022 / FedNow / ACH rails (`Moov OSS`, `Midaz`, `ISO 20022 pain.001`), and instant cross-border settlement protocols (`Rafiki / Interledger`, `Mojaloop`, `Stellar`, `BTCPay Server`) — ideal for fintech architects, marketplace engineers, payment ops teams, and open-source builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Instant Payouts (Stripe Connect)](https://stripe.com)**  
  Global marketplace and platform payout API disbursing funds within minutes to eligible debit cards (Visa Direct/Mastercard Send) and real-time bank accounts with automated KYC and 1099 tax reporting.

- **[Trolley (formerly PaymentRails)](https://trolley.com)**  
  Purpose-built global payout platform enabling marketplaces and creator platforms to send instant mass payouts across 215+ countries with built-in tax compliance and white-label onboarding.

- **[Hyperwallet (a PayPal Service)](https://hyperwallet.com)**  
  Enterprise global mass-payout platform supporting push-to-card, local real-time bank transfers, PayPal/Venmo wallets, and automated multi-currency disbursements.

- **[Tipalti](https://tipalti.com)**  
  End-to-end payables and global partner payout automation suite featuring self-service supplier onboarding, KPMG-approved tax compliance, OFAC sanctions screening, and instant cross-border rails.

- **[Astra](https://astra.finance)**  
  Automated payment routing and instant disbursement API unifying Visa Direct, Mastercard Send, RTP, FedNow, and Same-Day ACH behind a single developer interface.

- **[Dwolla](https://dwolla.com)**  
  Account-to-account (A2A) payment infrastructure API powering RTP, FedNow instant payouts, Same-Day ACH, and white-label bank-linked disbursements for US platforms.

- **[TabaPay](https://tabapay.com)**  
  Unified instant money movement platform specializing in ultra-low-latency push-to-card disbursements (Visa Direct, Mastercard Send, Maestro, NYCE, STAR) and real-time bank rails.

- **[Moov](https://moov.io)**  
  Developer-first cloud-native payment processor and ledger API supporting real-time RTP, FedNow, push-to-card, and ACH payouts with embedded KYC/KYB compliance.

- **[Wise Platform](https://wise.com)**  
  Global cross-border payments infrastructure API allowing banks and enterprises to deliver instant, transparent mid-market FX international payouts to 160+ countries.

- **[Payoneer](https://payoneer.com)**  
  Global cross-border payment and mass-payout platform connecting marketplaces and B2B enterprises with local receiving accounts and rapid multi-currency contractor disbursements.

## Open-Source GitHub Projects

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  
  Apache-2.0 open-source Rust payment switch and orchestration router by Juspay connecting platforms to 50+ global payment and payout processors with intelligent failover routing, reconciliation, and PCI-compliant vaulting.

- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  
  Apache-2.0 distributed financial accounting database written in Zig engineered for mission-critical, high-throughput double-entry ledger clearing (1M+ TPS) with strict serializability and zero balance drift.

- **[Blnk (`blnkfinance/blnk`)](https://github.com)**  
  Apache-2.0 open-source developer-first financial ledger in Go providing multi-currency wallets, escrow holds, automated payout reconciliation, and webhook notifications for fintechs and marketplaces.

- **[Formance Ledger (`formancehq/ledger`)](https://github.com)**  
  Apache-2.0 programmable double-entry financial ledger featuring the Numscript domain-specific language to model complex marketplace fee splits, escrow releases, and instant payout waterfalls.

- **[Apache Fineract (`apache/fineract`)](https://github.com)**  
  Apache-2.0 mature open-source core banking and digital wallet platform providing multi-currency accounts, automated disbursement schedules, loan/advance payouts, and double-entry accounting.

- **[Moov Open-Source Financial Protocols (`moov-io/ach`, `moov-io/wire`, `moov-io/iso20022`)](https://github.com)**  
  Apache-2.0 suite of Go libraries and Docker microservices implementing NACHA ACH, Fedwire, and ISO 20022 (`pain.001` / `pacs.008`) real-time payment message generation and validation.

- **[Rafiki / Interledger (`interledger/rafiki`)](https://github.com)**  
  Apache-2.0 open-source Interledger Protocol (ILP) and Open Payments server enabling instant, interoperable cross-currency streaming micropayments and wallet-to-wallet payouts.

- **[Mojaloop (`mojaloop/mojaloop`)](https://github.com)**  
  Apache-2.0 Linux Foundation open-source real-time payment switch blueprint connecting digital wallets, banks, and merchants for instant, low-cost national and cross-border disbursements.

- **[Midaz (`LerianStudio/midaz`)](https://github.com)**  
  Apache-2.0 modern open-source cloud-native core banking and multi-asset ledger engine built in Go and Rust for high-concurrency wallet balances and real-time payout settlement.

- **[Kill Bill (`killbill/killbill`)](https://github.com)**  
  Apache-2.0 open-source subscription billing, invoicing, and payment orchestration platform supporting multi-gateway payout plugins, automated retries, and double-entry ledgers.

- **[Stellar Core & Horizon (`stellar/stellar-core`)](https://github.com)**  
  Apache-2.0 open-source decentralized financial settlement network and Anchor APIs (`SEP-24` / `SEP-31`) enabling 5-second cross-border stablecoin-to-local-bank instant payouts.

- **[BTCPay Server (`btcpayserver/btcpayserver`)](https://github.com)**  
  MIT-licensed self-hosted payment processor featuring automated Pull Payments and Lightning Network instant global disbursements with zero intermediary fees.

- **[Mifos X (`openMF/web-app`)](https://github.com)**  
  MPL-2.0 open-source digital financial services and mobile-money disbursement portal built on Apache Fineract for microfinance, agent networks, and instant wallet payouts.

- **[ISO 20022 & SEPA XML Generators (`topics/iso20022`)](https://github.com)**  
  Open-source Python, Java, Go, and TypeScript libraries generating bank-ready `pain.001` (Customer Credit Transfer Initiation) and `pacs.008` instant credit transfer messages.

- **[OpenSanctions & Yente (`opensanctions/yente`)](https://github.com)**  
  MIT-licensed self-hosted AML/KYC sanctions and PEP screening API used before executing instant payouts to block sanctioned beneficiaries in real time.

- **[Flagsmith / GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  
  MIT-licensed ultra-fast Rust/Node/Python decision engine used to route instant payouts dynamically across UPI/IMPS, RTP, Visa Direct, or ACH based on corridor, amount, and velocity limits.

- **[Temporal (`temporalio/temporal`)](https://github.com)**  
  MIT-licensed durable execution engine orchestrating multi-step payout sagas (ledger debit -> compliance check -> bank rail dispatch -> webhook retry -> compensating refund on failure).

### Additional Strong Open-Source Options

- **[Twisp / Ledger-as-Code (`topics/double-entry-ledger`)](https://github.com)** for GraphQL and SQL double-entry accounting schemas enforcing idempotent journal postings and zero-sum balance invariants.
- **[NachaLibre (`topics/nacha`)](https://github.com)** for open-source generation and parsing of US NACHA Same-Day ACH credit push files for batch and scheduled payouts.
- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com)** for programmatic tax withholding calculations (such as contractor TDS or backup withholding) prior to net payout disbursement.
- **[Apache Kafka (`apache/kafka`)](https://github.com)** for durable, ordered event streaming decoupling high-volume payout webhook events from downstream ledger settlement workers.
