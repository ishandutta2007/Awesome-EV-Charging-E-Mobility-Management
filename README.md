<p align="center">
  <img src="assets/banner.svg" alt="Awesome EV Charging & E-Mobility Management Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/OCPP-1.6J%20%7C%202.0.1%20%7C%202.1-00d9f5?style=flat-square" alt="OCPP Versions" />
  <img src="https://img.shields.io/badge/ISO%2015118-Plug%20%26%20Charge-00f5a0?style=flat-square" alt="ISO 15118" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome EV Charging & E-Mobility Management

> **Curated List of SaaS/Commercial Charge Point Management Systems (CPMS) & Open-Source GitHub Projects**  
> *Focused on OCPP 1.6J / 2.0.1 / 2.1 Protocol Stacks, ISO 15118 Plug & Charge, OCPI Roaming Hubs, Smart Dynamic Load Balancing (DLM) & EV Fleet Telemetry*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **EV Charging & E-Mobility Management**. These Charge Point Management Systems (CPMS), firmware stacks, and roaming engines orchestrate public and private Electric Vehicle Supply Equipment (EVSE) networks—handling OCPP 1.6J and OCPP 2.0.1/2.1 charger communications, ISO 15118 Plug & Charge authentication, OCPI peer-to-peer roaming, dynamic grid load balancing, and kWh/time-based billing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **EV Charging Management Software (CPMS)** market is valued at approximately **$1.9B–$3.5B in 2026**, growing at a **20%–30% CAGR** as operators shift from hardware land-grabs to software-driven profitability, smart grid integration, and fleet electrification. The sector is **moderately fragmented**: while major energy, enterprise, and hardware-backed incumbents anchor the top tier, open standards like **OCPP** and **OCPI** enable dozens of specialized independent software vendors (ISVs) and white-label platforms to compete across niche verticals.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation), descending.*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Shell Recharge Solutions (formerly Greenlots)](https://shell.com)** | Enterprise EV charging software and network operations platform managing public fast-charging corridors, commercial workplaces, and utility-grade load management. | **$273.7B** annual revenue / **~$276B** market cap (Shell plc) | **Enterprise quote** (recurring SaaS fee per port/connector via SKY platform) | **No public free trial** (custom pilot or demo available through enterprise sales) |
| **[SAP E-Mobility](https://sap.com)** | Cloud-native EV charging and e-mobility management solution built on SAP BTP enabling Charge Point Operators, fleets, and enterprises to manage chargers, reimbursement workflows, and SAP S/4HANA billing. | **€36.8B (~$42B)** annual revenue / **~$235B** market cap (SAP SE) | **Enterprise quote** (SAP BTP consumption/subscription-based per connected charge point) | **14-day basic trial** (shared tenant with pre-populated sample data; excludes admin rights, customization, master data management, and external integrations) |
| **[ChargePoint](https://chargepoint.com)** | Global EV charging network and cloud management platform offering commercial AC/DC hardware, fleet depot optimization, driver mobile apps, and 24/7 station monitoring. | **$411.2M** annual revenue / **~$365M** market cap (NYSE: CHPT) | **$200–$280/port/year** (Base/Power Plans); **$300–$500+/port/year** (Commercial/Enterprise) | **No self-serve free trial** (hardware-tied subscription; Essential tier on select hardware like CPF50 waives upfront fee via driver session fee share; sales demo only) |
| **[Driivz (by Vontier)](https://driivz.com)** | End-to-end EV charging and smart energy management SaaS powering large-scale CPOs and utilities with self-healing charger diagnostics, dynamic load management, and complex billing tariffs. | **~$200M** acquisition valuation (acquired by Vontier) | **~$600–$800/port/year** (industry benchmark for enterprise quote-based deployments) | **No free trial or freemium tier** (custom product demo & consultation only) |
| **[Monta](https://monta.com)** | Modern EV charging operating platform connecting Charge Point Operators, installers, fleets, and EV drivers with automated pricing rules, sponsored home charging, and roaming hubs. | **$155M+** valuation (€80M Series B) | **€300/year** (Starter, up to 200 charge points + 5% tx fee); **€500/mo + €5/AC or €8/DC socket/mo** (Advanced + 2% tx fee) | **Free forever for personal/home use** (up to **3 charge points** via Monta Charge App) |
| **[Blink Charging (Blink Network)](https://blinkcharging.com)** | Turnkey EV charging operator and cloud network platform managing Level 2 and DC fast chargers across commercial, municipal, and fleet locations worldwide. | **~$88M** TTM revenue / **~$35M** market cap (NASDAQ: BLNK) | **$20/port/month** ($240/port/yr) for Level 2; **$40/port/month** ($480/port/yr) for DC Fast Chargers | **No free trial** (network connectivity & 24/7 NOC fees apply from hardware activation) |
| **[EVBox (Everon)](https://evbox.com)** | Enterprise EV charging hardware and cloud management platform delivering OCPP-compliant station operations, split-billing for home/workplace charging, and roaming network connectivity. | **~$25M–$100M** historical revenue (private; Everon discontinued) | **Discontinued** (Everon software platform wound down; chargers must be repointed via OCPP) | **Discontinued** (no active free tier or trial; legacy Everon subscriptions ended) |
| **[AMPECO](https://ampeco.com)** | White-label, hardware-agnostic EV charging management platform built for large CPOs, utilities, and fleets featuring full OCPP 2.0.1 support, OCPI roaming, and extensible APIs. | **~$10M–$14M** est. annual revenue ($42.6M total funding) | **Enterprise quote** (custom-quoted based on network size and selected modules) | **No self-serve free trial** (guided live software demo available on request) |
| **[Wevo Energy](https://wevo.energy)** | AI-driven EV charging software specializing in high-density multi-unit residential, workplace, and fleet depot charging with real-time dynamic load balancing and solar integration. | **~$13M** acquisition valuation (acquired by SolarEdge) | **€3.99/charger/month** (self-service, no setup fees or long-term minimum) | **30-day free trial** (full self-service access with no setup fee) |
| **[Virta](https://virta.global)** | Global EV charging platform and energy ecosystem combining charger management, Vehicle-to-Grid (V2G) demand-response services, roaming, and white-label driver apps. | **Private** (undisclosed; backed by European energy & VC funds) | **Enterprise quote** (monthly platform fee + per-socket or per-kWh usage fee; hardware bundles include up to 36 months) | **No self-serve free trial** (evaluation terms & demos available via sales inquiry) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars, descending.*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Open-source workflow automation platform used by CPOs to orchestrate OCPP webhook alerts, Slack/Teams charger-offline notifications, CRM sync, and automated billing triggers.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Industry-standard open-source observability and visualization platform powering live CPO operations centers—monitoring charger uptime, session kWh curves, and grid transformer load.

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** [![Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Full-featured open-source ERP suite integrated via webhooks/APIs with OCPP CSMS backends to automate CPO customer subscriptions, GST/VAT tax invoicing, RFID card inventory, and field maintenance tickets.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Modern open-source ERP platform supporting fleet asset management, charger maintenance work orders, and automated utility/driver billing workflows.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source Identity and Access Management (IAM) provider supplying OAuth2/OIDC authentication for EV driver mobile apps, CPO operator portals, and ISO 15118 PKI certificate workflows.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  High-throughput open-source event streaming platform ingesting real-time `MeterValues` telemetry (voltage, amperage, kWh, SoC) from tens of thousands of concurrent chargers.

- **[Authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** [![Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source identity provider for securing multi-tenant CPO dashboards, fleet portals, and OCPP API gateways.

- **[TimescaleDB (`timescale/timescaledb`)](https://github.com/timescale/timescaledb)** [![Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  PostgreSQL-based open-source time-series database ideal for storing high-frequency EVSE meter readings, session analytics, and load-balancing history.

- **[EMQX (`emqx/emqx`)](https://github.com/emqx/emqx)** [![Stars](https://img.shields.io/github/stars/emqx/emqx?style=social&color=white)](https://github.com/emqx/emqx/stargazers)  
  Scalable open-source MQTT broker connecting smart home chargers, solar inverters, and edge energy gateways to cloud CPMS backends.

- **[Lago (`getlago/lago`)](https://github.com/getlago/lago)** [![Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metered billing and usage-based pricing engine capable of rating real-time per-kWh, per-minute, and idle-fee OCPP charging session events.

- **[OSRM (`Project-OSRM/osrm-backend`)](https://github.com/Project-OSRM/osrm-backend)** [![Stars](https://img.shields.io/github/stars/Project-OSRM/osrm-backend?style=social&color=white)](https://github.com/Project-OSRM/osrm-backend/stargazers)  
  High-performance open-source routing engine supporting EV range-aware route planning and charging-stop optimization.

- **[evcc (`evcc-io/evcc`)](https://github.com/evcc-io/evcc)** [![Stars](https://img.shields.io/github/stars/evcc-io/evcc?style=social&color=white)](https://github.com/evcc-io/evcc/stargazers)  
  Modern, ultra-popular open-source EV charge controller and home/depot energy management system written in Go optimizing surplus solar PV charging, dynamic electricity tariffs, and battery storage across 100+ chargers.

- **[Traccar (`traccar/traccar`)](https://github.com/traccar/traccar)** [![Stars](https://img.shields.io/github/stars/traccar/traccar?style=social&color=white)](https://github.com/traccar/traccar/stargazers)  
  Leading open-source GPS fleet tracking and telematics platform monitoring commercial EV State-of-Charge (SoC), odometer telemetry, geofenced depot arrivals, and route dispatch.

- **[Valhalla (`valhalla/valhalla`)](https://github.com/valhalla/valhalla)** [![Stars](https://img.shields.io/github/stars/valhalla/valhalla?style=social&color=white)](https://github.com/valhalla/valhalla/stargazers)  
  Open-source routing engine with elevation-adjusted energy consumption modeling for EVs and commercial fleets.

- **[Kill Bill (`killbill/killbill`)](https://github.com/killbill/killbill)** [![Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Open-source subscription billing and payment platform for recurring CPO memberships and automated EV charging invoices.

- **[SteVe (`steve-community/steve`)](https://github.com/steve-community/steve)** [![Stars](https://img.shields.io/github/stars/steve-community/steve?style=social&color=white)](https://github.com/steve-community/steve/stargazers)  
  Battle-tested, widely deployed open-source OCPP server written in Java providing charger registration, RFID authorization, smart-charging profiles, transaction logs, and a clean web administration portal.

- **[MobilityHouse `ocpp` (`mobilityhouse/ocpp`)](https://github.com/mobilityhouse/ocpp)** [![Stars](https://img.shields.io/github/stars/mobilityhouse/ocpp?style=social&color=white)](https://github.com/mobilityhouse/ocpp/stargazers)  
  Leading open-source Python implementation of the Open Charge Point Protocol supporting **OCPP 1.6J, OCPP 2.0.1, and OCPP 2.1** JSON/WebSocket schemas for building custom CSMS backends and charger simulators.

- **[ocpp-go (`lorenzodonini/ocpp-go`)](https://github.com/lorenzodonini/ocpp-go)** [![Stars](https://img.shields.io/github/stars/lorenzodonini/ocpp-go?style=social&color=white)](https://github.com/lorenzodonini/ocpp-go/stargazers)  
  Comprehensive, strongly typed open-source Go library implementing OCPP 1.6J and OCPP 2.0.1 Central System and Charge Point state machines with TLS security profiles.

- **[CitrineOS (`citrineos/citrineos-core`)](https://github.com/citrineos/citrineos-core)** [![Stars](https://img.shields.io/github/stars/citrineos/citrineos-core?style=social&color=white)](https://github.com/citrineos/citrineos-core/stargazers)  
  Flagship Linux Foundation Energy (LF Energy) open-source Charge Point Management System (CSMS) built in TypeScript/Node.js implementing native **OCPP 2.0.1** certification, modular microservices, and Hasura GraphQL APIs.

- **[EVerest (`EVerest/everest-core`)](https://github.com/EVerest/everest-core)** [![Stars](https://img.shields.io/github/stars/EVerest/everest-core?style=social&color=white)](https://github.com/EVerest/everest-core/stargazers)  
  Premier LF Energy open-source modular software stack for EV charging stations—supporting AC/DC charging control, **ISO 15118-2/-20 Plug & Charge**, OCPP 1.6J/2.0.1, DIN 70121, and energy management inside charger hardware.

- **[OpenEVSE (`OpenEVSE/ESP32_WiFi_V4.x`)](https://github.com/OpenEVSE/ESP32_WiFi_V4.x)** [![Stars](https://img.shields.io/github/stars/OpenEVSE/ESP32_WiFi_V4.x?style=social&color=white)](https://github.com/OpenEVSE/ESP32_WiFi_V4.x/stargazers)  
  Industry-standard open-source hardware and ESP32 firmware platform for SAE J1772 / Type 2 EV charging stations with MQTT, OCPP 1.6J, solar divert, and REST/WebSocket APIs.

- **[Josev (`SwitchEV/josev`)](https://github.com/SwitchEV/josev)** [![Stars](https://img.shields.io/github/stars/SwitchEV/josev?style=social&color=white)](https://github.com/SwitchEV/josev/stargazers)  
  Open-source Python implementation of **ISO 15118-2 and ISO 15118-20** (Vehicle-to-Grid communication interface) enabling Plug & Charge TLS handshakes and bidirectional V2G power transfer.

- **[OCPP-Rpc (`mikuso/ocpp-rpc`)](https://github.com/mikuso/ocpp-rpc)** [![Stars](https://img.shields.io/github/stars/mikuso/ocpp-rpc?style=social&color=white)](https://github.com/mikuso/ocpp-rpc/stargazers)  
  Clean, zero-dependency open-source Node.js/TypeScript OCPP-J RPC client and server library supporting OCPP 1.6, 2.0.1, and 2.1 subprotocols and custom middleware.

- **[MaEVe CSMS (`thoughtworks/maeve-csms`)](https://github.com/thoughtworks/maeve-csms)** [![Stars](https://img.shields.io/github/stars/thoughtworks/maeve-csms?style=social&color=white)](https://github.com/thoughtworks/maeve-csms/stargazers)  
  Cloud-native open-source OCPP 2.0.1 Charge Station Management System written in Go by Thoughtworks featuring ISO 15118 Plug & Charge certificate management and OCPI 2.2 roaming.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add your SaaS platform (with Company Size, Starting Pricing, and Free Tier/Trial Limits) or Open-Source project (with Stars_Badge).
3. Submit a Pull Request with a brief, factual description.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-EV-Charging-E-Mobility-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-EV-Charging-E-Mobility-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring this curated list! If you found it useful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new EV charging & e-mobility resources
- 📢 **Sharing** it with your team and community
- ☕ **[Sponsor / Buy me a coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, company valuations, and open-source Stars_Counts are compiled from public sources and are subject to change. Always verify current terms directly with the respective vendor or repository.
