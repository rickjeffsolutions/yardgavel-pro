# YardGavel Pro
> The livestock auction platform that doesn't smell like the livestock

YardGavel Pro is an early-stage tool designed for county fair auctioneers and regional sale barns running on spiral notebooks and decade-old spreadsheets. The concept covers the full sale-day workflow — from check-in and lot staging through bidding and seller payout — for operations moving 200 or more head per week.

## Features
- USDA ear tag scanning to identify and track individual animals through the sale
- Real-time lot sequencing so the ring and the office stay in sync
- Bidder paddle registration and assignment
- Certified scale integration for weight-based lot pricing
- Same-day ACH payout to sellers when the hammer drops

## Integrations
ACH payment processing and certified scale hardware interfaces are modeled in the concept but not yet wired to live providers. USDA tag scanning is stubbed for standard EID reader input.

## Architecture
This is a single-application prototype with a straightforward data model built around sales, lots, bidders, and transactions. No external services are connected at this stage; the codebase is organized to make those integrations the logical next step. Infrastructure and persistence details are not yet defined.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT