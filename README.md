# Advanced-Phishing-Defense-Lab

## Overview
An end-to-end email security exercise: simulate attacks, measure behavior, then harden the domain and train users to bring risk down.

## Objectives

- Establish a baseline against realistic phishing lures.

- Implement strong email authentication and monitoring.

- Provide incident response guidance tied to ATT&CK.

## Setup

**Platform:** GoPhish

**Cohort:** 50 recipients (training environment)

**Domain controls:** SPF, DKIM, DMARC (AWS Route 53)

## What I did

- Ran a controlled GoPhish campaign that set a 25% click-through baseline and showed where training and technical controls were most needed.

- Configured SPF, DKIM, and a strict DMARC policy in Route 53 which, combined with user education and tuning, dropped successful phish from 25% to under 5% in later rounds.

- Mapped the activity to ATT&CK technique T1566 and produced concise response guides for reporting, triage, and containment that were shared with the training group.

## Playbook highlights

- Reporter flow and evidence collection

- Message header analysis and URL detonation steps

- Account safeguarding and mailbox search procedures

## Results

- Significant reduction in risky clicks after deploying authentication controls and targeted training.

- Clear escalation path documented for future incidents.

## Reproduce the lab

- Stand up GoPhish and create a baseline campaign tailored to your user group.

- Configure SPF, DKIM, and DMARC for your domain; verify alignment and deliverability.

- Rerun the campaign after training and control changes, then compare outcomes and document the improvement.
