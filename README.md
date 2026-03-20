## Inspiration
We built this system to prevent fraud in parametric insurance platforms used by delivery workers.

## What it does
This platform verifies delivery worker claims using AI, GPS validation, and anti-spoof detection.

## How we built it
We designed a web-based platform using AI, sensor validation, and external APIs.

## Challenges we ran into
Detecting fake GPS and coordinated fraud rings was difficult.

## Accomplishments that we're proud of
We built a multi-layer fraud detection architecture with adversarial defense.

## What we learned
We learned about parametric insurance, fraud detection, and adversarial security design.

## What's next
We plan to implement real-time AI fraud detection and full working prototype.


## Persona Based Scenario
A delivery worker travels daily in city conditions.  
If extreme weather, accident, or delay occurs, the worker can claim parametric insurance.  
The system verifies the claim using GPS, sensor data, and external APIs before payout.


## Workflow
Worker → Mobile/Web App → Location + Sensor Check → Weather API → AI Risk Engine → Approve / Flag / Reject


## Weekly Premium Model
Workers pay a small weekly premium.  
If parametric conditions are triggered (rain, accident, delay), automatic payout happens.  
This avoids manual insurance approval delays.


## Parametric Trigger Logic

Triggers used:
- Weather API
- GPS location
- Motion sensor
- Claim history
- Device verification

If conditions match → payout allowed


## AI / ML Usage

We use AI for:
- Fraud detection
- Behavior analysis
- Cluster detection
- Risk scoring
- Pattern anomaly detection


## Fraud Detection Strategy

System detects fraud using:
- GPS vs IP mismatch
- No motion sensor activity
- Same location for many users
- Same device fingerprint
- Same time claim

Fraud ring detected using clustering algorithms.


## Tech Stack

Frontend: React  
Backend: Python Flask  
Database: MongoDB  
AI: TensorFlow / ML  
APIs: Weather API, GPS API  


## Development Plan

Phase 1 — Idea + Architecture  
Phase 2 — Prototype  
Phase 3 — AI fraud detection  
Phase 4 — Full platform  


## Adversarial Defense & Anti-Spoofing Strategy

We use multi-layer verification.

Layer 1 — GPS check  
Layer 2 — IP location check  
Layer 3 — Sensor validation  
Layer 4 — Weather API check  
Layer 5 — AI behavior analysis  
Layer 6 — Risk scoring  

If risk score is high → claim flagged.

Fraud rings detected using clustering algorithms.

Honest workers protected using manual verification option.
