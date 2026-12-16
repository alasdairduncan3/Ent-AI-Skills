---
name: invoice-maker
description: Use when someone needs a draft training invoice in USD based on a client's service, number of days, and daily rate.
---

# Invoice Maker

## Purpose

Prepare a clearly labeled draft invoice for training services using only the details supplied by the user.

## Required inputs

- Client name
- Service description
- Number of days
- Daily rate in USD

## Steps

1. Check that all four required inputs are present and usable.
2. Ask for any missing or invalid details before calculating.
3. Calculate the service amount as `number of days × daily rate`.
4. Format the daily rate and total in USD to two decimal places.
5. Present the result as an invoice labeled **DRAFT**.

## Business rules

- Use only the client, service, days, and rate provided by the user.
- Do not add taxes, fees, discounts, or other charges unless separately provided and explicitly requested; this skill's calculation is days multiplied by rate.
- Never invent charges or send an invoice.

## Missing or invalid data

- If any required input is missing, ask for it before doing any calculation.
- The client and service must be provided as non-empty descriptions.
- Days must be a positive number; the daily rate must be a non-negative number.
- If a number is invalid or unclear, ask the user to correct or clarify it and do not calculate yet.

## Expected output

Include:

- The **DRAFT** label
- Client and service
- Number of days and daily rate
- The multiplication, such as `2 days × $150.25/day`
- The total in USD to two decimal places

## Worked example

Fictional inputs: client **Contoso Sample Academy**, service **Instructor-led training**, **2** days, daily rate **$150.25**.

**DRAFT**

- Client: Contoso Sample Academy
- Service: Instructor-led training
- Calculation: 2 days × $150.25/day
- Total: **$300.50 USD**