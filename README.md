# Hikvision AIoT Camera Intelligence Platform

> **Domain:** Video Analytics / AIoT

## Overview

A camera intelligence platform for Hikvision deployments where events from cameras or NVRs are pulled through ISAPI, enriched by an AI service, and correlated with business or security systems. The design fits retail loss prevention, perimeter monitoring, smart parking, people counting, and industrial safety settings where camera events become part of broader workflows rather than isolated alerts.

## Approach

- Used ISAPI-driven event and metadata retrieval as the backbone rather than assuming raw stream processing everywhere.
- Added enrichment layers that correlate events with POS, access-control, and site context to improve incident meaning.
- Defined dashboards and ticketing flows so security and operations teams can act on correlated events instead of camera noise.
- Made firmware patching, vault-backed credentials, VLAN isolation, MFA, and masking part of the operating model.
- Positioned the business model around per-site deployment, monthly monitoring, and analytics licensing.

## Skills & Technologies

- ISAPI
- NVR Integration
- Event Enrichment
- Security Hardening
- Dashboard Design
- POS Correlation
- Access Control Integration
- Operational Alerting
