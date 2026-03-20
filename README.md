# Crownsheild – AI Parametric Insurance Platform

## Inspiration
We built this system to prevent fraud in parametric insurance platforms used by delivery workers.

## What it does
This platform verifies delivery worker claims using AI, GPS validation, and anti-spoof detection.

## How we built it
We designed a web-based platform using AI, sensor validation, and external APIs.

## Challenges we ran into
Detecting fake GPS and fraud rings was difficult.

## Accomplishments that we're proud of
We built a multi-layer fraud detection architecture.

## What we learned
We learned about parametric insurance, fraud detection, and adversarial defense.

## What's next
We plan to implement real-time AI fraud detection.

## Persona Based Scenario
Delivery worker claims insurance during bad weather.

## Workflow
Worker → App → Verification → Risk Score → Approval / Reject

## Weekly Premium Model
Users pay weekly premium. Payout triggered by weather / accident / delay.

## Parametric Trigger
Weather API + GPS + sensor + history

## AI/ML Usage
Fraud detection, anomaly detection, risk scoring.

## Fraud Detection Strategy
Cluster detection, GPS mismatch, behavior analysis.

## Tech Stack
Python, Flask, React, MongoDB, Weather API, GPS API

## Development Plan
Phase 1: Design
Phase 2: Prototype
Phase 3: AI integration

## Adversarial Defense & Anti-Spoofing Strategy
Multi-layer verification:
GPS + IP + Sensor + Weather + Behavior AI
Risk score used to flag fraud.