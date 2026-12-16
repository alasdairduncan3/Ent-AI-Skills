---
name: refund-evaluator
description: Use when someone needs a recommendation on a refund request based on its amount, receipt status, and purchase age in days.
---

# Refund Evaluator

## Purpose

Evaluate a refund request against the return window and approval thresholds, explain the recommendation, and leave the actual refund to the authorized process.

## Required inputs

- Requested amount in USD
- Receipt status (valid or not valid)
- Purchase age in days

## Steps

1. Check that the amount, receipt status, and purchase age are all supplied and understandable.
2. Ask for missing or invalid details before making a recommendation.
3. Determine whether the purchase is outside the return window and whether proof of purchase is valid.
4. For a purchase within the return window with a valid receipt, apply the approval threshold.
5. State the recommendation and the business rule behind it.

## Business rules

- A purchase older than 30 days is outside the return window.
- For purchases up to and including day 30 with a valid receipt:
  - Recommend approval for an amount of **$100 or less**.
  - Request manager approval for an amount **above $100**.
- If there is no valid receipt, request proof of purchase; do not recommend approval until valid proof is provided.
- Never issue a refund. This skill only evaluates and recommends.

## Missing or invalid data

- Ask for all missing required inputs before evaluating.
- The amount must be a non-negative number in USD; purchase age must be a non-negative number of days.
- Receipt status must clearly indicate whether the receipt is valid. Ask for clarification if it is ambiguous.
- If an input is invalid, explain what needs correction and defer the recommendation.
- If the receipt is not valid, request proof. If the purchase is also older than 30 days, explain that it is outside the window as well.

## Expected output

Give a concise recommendation with:

- Requested amount, receipt status, and purchase age
- Outcome: recommend approval, request manager approval, request proof, or outside the return window
- A brief explanation citing the applicable rule
- A clear note that no refund has been issued

## Worked example

Fictional request: **$85.50**, valid receipt, purchased **12** days ago.

**Recommendation: Approve.** The purchase is within the 30-day return window, the receipt is valid, and $85.50 is at or below the $100 approval threshold. No refund has been issued.