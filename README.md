# Awesome-EV-Charging-E-Mobility-Management

## Top EV Charging & E-Mobility Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Charge Point Management Systems (CPMS), OCPP 1.6J / 2.0.1 / 2.1 Protocol Stacks, ISO 15118 Plug & Charge, OCPI Roaming Hubs, Smart Load Balancing (DLM) & EV Fleet Telemetry*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **EV Charging & E-Mobility Management**. These Charge Point Management Systems (CPMS), firmware stacks, and roaming engines orchestrate public and private Electric Vehicle Supply Equipment (EVSE) networks—handling OCPP 1.6J and OCPP 2.0.1/2.1 charger communications, ISO 15118 Plug & Charge authentication, OCPI peer-to-peer roaming, dynamic grid load balancing, and kWh/time-based billing.



**Examples** include SAP E-Mobility, ChargePoint, EVBox (Everon), Driivz (Vontier), Monta, Virta, AMPECO, Greenlots (Shell Recharge Solutions), Wevo Energy, and Blink Charging (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack Charge Point Management Systems (CitrineOS, SteVe, OpenCSMS, OCPP-Server), embedded EV charger firmware & ISO 15118 stacks (EVerest, OpenEVSE, Josev), smart solar/home & depot load balancers (evcc), and multi-protocol OCPP libraries — ideal for Charge Point Operators (CPOs), e-mobility platform architects, embedded firmware engineers, and fleet electrification teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[SAP E-Mobility](https://sap.com)** | Cloud-native EV charging and e-mobility management solution built on SAP BTP enabling Charge Point Operators, fleets, and enterprises to manage chargers, reimbursement workflows, and SAP S/4HANA billing. | Enterprise quote (SAP BTP consumption/subscription-based per connected charge point) | **14-day basic trial** (shared tenant with pre-populated sample data; excludes admin rights, customization, master data management, and external integrations) |
| **[ChargePoint](https://chargepoint.com)** | Global EV charging network and cloud management platform offering commercial AC/DC hardware, fleet depot optimization, driver mobile apps, and 24/7 station monitoring. | **$200–$280/port/year** (Base/Power Plans); **$300–$500+/port/year** (Commercial/Enterprise) | **No self-serve free trial** (hardware-tied subscription; Essential tier on select hardware like CPF50 waives upfront fee via driver session fee share; sales demo only) |
| **[EVBox (Everon)](https://evbox.com)** | Enterprise EV charging hardware and cloud management platform delivering OCPP-compliant station operations, split-billing for home/workplace charging, and roaming network connectivity. | **Discontinued** (Everon software platform wound down; chargers must be repointed via OCPP) | **Discontinued** (no active free tier or trial; legacy Everon subscriptions ended) |
| **[Driivz (by Vontier)](https://driivz.com)** | End-to-end EV charging and smart energy management SaaS powering large-scale CPOs and utilities with self-healing charger diagnostics, dynamic load management, and complex billing tariffs. | **~$600–$800/port/year** (industry benchmark for enterprise quote-based deployments) | **No free trial or freemium tier** (custom product demo & consultation only) |
| **[Monta](https://monta.com)** | Modern EV charging operating platform connecting Charge Point Operators, installers, fleets, and EV drivers with automated pricing rules, sponsored home charging, and roaming hubs. | **€300/year** (Starter, up to 200 charge points + 5% tx fee); **€500/mo + €5/AC or €8/DC socket/mo** (Advanced + 2% tx fee) | **Free forever for personal/home use** (up to **3 charge points** via Monta Charge App) |
| **[Virta](https://virta.global)** | Global EV charging platform and energy ecosystem combining charger management, Vehicle-to-Grid (V2G) demand-response services, roaming, and white-label driver apps. | **Enterprise quote** (monthly platform fee + per-socket or per-kWh usage fee; hardware bundles include up to 36 months) | **No self-serve free trial** (evaluation terms & demos available via sales inquiry) |
| **[AMPECO](https://ampeco.com)** | White-label, hardware-agnostic EV charging management platform built for large CPOs, utilities, and fleets featuring full OCPP 2.0.1 support, OCPI roaming, and extensible APIs. | **Enterprise quote** (custom-quoted based on network size and selected modules) | **No self-serve free trial** (guided live software demo available on request) |
| **[Shell Recharge Solutions (formerly Greenlots)](https://shell.com)** | Enterprise EV charging software and network operations platform managing public fast-charging corridors, commercial workplaces, and utility-grade load management. | **Enterprise quote** (recurring SaaS fee per port/connector via SKY platform) | **No public free trial** (custom pilot or demo available through enterprise sales) |
| **[Wevo Energy](https://wevo.energy)** | AI-driven EV charging software specializing in high-density multi-unit residential, workplace, and fleet depot charging with real-time dynamic load balancing and solar integration. | **€3.99/charger/month** (self-service, no setup fees or long-term minimum) | **30-day free trial** (full self-service access with no setup fee) |
| **[Blink Charging (Blink Network)](https://blinkcharging.com)** | Turnkey EV charging operator and cloud network platform managing Level 2 and DC fast chargers across commercial, municipal, and fleet locations worldwide. | **$20/port/month** ($240/port/yr) for Level 2; **$40/port/month** ($480/port/yr) for DC Fast Chargers | **No free trial** (network connectivity & 24/7 NOC fees apply from hardware activation) |



## Open-Source GitHub Projects



- **[CitrineOS (`citrineos/citrineos-core`)](https://github.com)**  

  Flagship Linux Foundation Energy (LF Energy) open-source Charge Point Management System (CSMS) built in TypeScript/Node.js implementing native **OCPP 2.0.1** certification, modular microservices, and Hasura GraphQL APIs.



- **[EVerest (`EVerest/everest-core`)](https://github.com)**  

  Premier LF Energy open-source modular software stack for EV charging stations—supporting AC/DC charging control, **ISO 15118-2/-20 Plug & Charge**, OCPP 1.6J/2.0.1, DIN 70121, and energy management inside charger hardware.



- **[SteVe (`steve-community/steve`)](https://github.com)**  

  Battle-tested, widely deployed open-source OCPP server written in Java providing charger registration, RFID authorization, smart-charging profiles, transaction logs, and a clean web administration portal.



- **[evcc (`evcc-io/evcc`)](https://github.com)**  

  Modern, ultra-popular open-source EV charge controller and home/depot energy management system written in Go optimizing surplus solar PV charging, dynamic electricity tariffs, and battery storage across 100+ chargers.



- **[OpenEVSE (`OpenEVSE/ESP32_WiFi_V4.x` & `OpenEVSE/openevse_esp32_firmware`)](https://github.com)**  

  Industry-standard open-source hardware and ESP32 firmware platform for SAE J1772 / Type 2 EV charging stations with MQTT, OCPP 1.6J, solar divert, and REST/WebSocket APIs.



- **[MobilityHouse `ocpp` (`mobilityhouse/ocpp`)](https://github.com)**  

  Leading open-source Python implementation of the Open Charge Point Protocol supporting **OCPP 1.6J, OCPP 2.0.1, and OCPP 2.1** JSON/WebSocket schemas for building custom CSMS backends and charger simulators.



- **[ocpp-go (`lorenzodonini/ocpp-go`)](https://github.com)**  

  Comprehensive, strongly typed open-source Go library implementing OCPP 1.6J and OCPP 2.0.1 Central System and Charge Point state machines with TLS security profiles.



- **[OCPP-Rpc / `ocpp-ts` (`mikuso/ocpp-rpc`)](https://github.com)**  

  Clean, zero-dependency open-source Node.js/TypeScript OCPP-J RPC client and server library supporting OCPP 1.6, 2.0.1, and 2.1 subprotocols and custom middleware.



- **[Josev (`SwitchEV/josev`)](https://github.com)**  

  Open-source Python implementation of **ISO 15118-2 and ISO 15118-20** (Vehicle-to-Grid communication interface) enabling Plug & Charge TLS handshakes and bidirectional V2G power transfer.



- **[MaEVe CSMS (`thoughtworks/maeve-csms`)](https://github.com)**  

  Cloud-native open-source OCPP 2.0.1 Charge Station Management System written in Go by Thoughtworks featuring ISO 15118 Plug & Charge certificate management and OCPI 2.2 roaming.



- **[Open Charging Network (`shareandcharge/ocn-node` - OCPI Roaming)](https://github.com)**  

  Open-source decentralized roaming hub implementing the **OCPI (Open Charge Point Interface)** protocol so independent CPOs and e-Mobility Service Providers (eMSPs) can interoperate seamlessly.



- **[TuxEVSE / OpenV2G (`v2g-liberty` / `OpenV2G`)](https://github.com)**  

  Open-source C/Python Vehicle-to-Grid (V2G) protocol implementations enabling bidirectional AC/DC discharging from EV batteries back into building microgrids and utility demand-response programs.



- **[Odoo Community Edition (`odoo/odoo`) & ERPNext (`frappe/erpnext`)](https://github.com)**  

  Full-featured open-source ERP suites integrated via webhooks/APIs with OCPP CSMS backends to automate CPO customer subscriptions, GST/VAT tax invoicing, RFID card inventory, and field maintenance tickets.



- **[Kill Bill (`killbill/killbill`) & Lago (`getlago/lago`)](https://github.com)**  

  Open-source metered billing and subscription engines capable of rating real-time per-kWh, per-minute, and idle-fee OCPP charging session events into automated customer invoices.



- **[Keycloak (`keycloak/keycloak`) & Authentik (`goauthentik/authentik`)](https://github.com)**  

  Open-source Identity and Access Management (IAM) providers supplying OAuth2/OIDC authentication for EV driver mobile apps, CPO operator portals, and ISO 15118 PKI certificate workflows.



- **[Apache Kafka (`apache/kafka`) & EMQX (`emqx/emqx`)](https://github.com)**  

  High-throughput open-source event streaming and MQTT brokers ingesting real-time `MeterValues` telemetry (voltage, amperage, kWh, SoC) from tens of thousands of concurrent chargers.



- **[TimescaleDB (`timescale/timescaledb`) & Grafana (`grafana/grafana`)](https://github.com)**  

  Industry-standard open-source time-series database and visualization platform powering live CPO operations centers—monitoring charger uptime, session kWh curves, and grid transformer load.



- **[OSRM (`Project-OSRM/osrm-backend`) & Valhalla (`valhalla/valhalla`)](https://github.com)**  

  High-performance open-source routing engines supporting EV range-aware route planning, elevation-adjusted energy consumption modeling, and charging-stop optimization.



- **[Traccar (`traccar/traccar`)](https://github.com)**  

  Leading open-source GPS fleet tracking and telematics platform monitoring commercial EV State-of-Charge (SoC), odometer telemetry, geofenced depot arrivals, and route dispatch.



- **[n8n (`n8n-io/n8n`)](https://github.com)**
