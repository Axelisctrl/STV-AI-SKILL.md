
---
name: stv-agreement-extractor
description: Extracts contractual parties, financial obligations, amounts, payment terms, dates, and supporting evidence from agreements for Source-to-Transaction Verification (STV).
---

# STV Agreement Extractor

## 1. Purpose

Extract structured contractual information from agreements to establish a reliable source of information for accounting transaction verification.

## 2. Instructions

When an agreement is provided:

1. Read the available document carefully.
2. Identify the contracting parties.
3. Identify the agreement reference.
4. Extract contractual amounts and currencies.
5. Identify applicable taxes, if explicitly stated.
6. Extract payment terms and due dates.
7. Identify effective dates and expiration dates.
8. Identify contractual obligations and conditions.
9. Record the source location or supporting quotation for each extracted field.
10. Identify missing, ambiguous, or conflicting information.

## 3. Extraction Rules

- Never invent missing information.
- Never assume that an unsigned document is a signed agreement.
- Distinguish between stated amounts and calculated amounts.
- Do not confuse subtotal, tax, and total amounts.
- Identify multiple payment obligations separately.
- Preserve the original currency.
- Flag contradictory contractual clauses.
- Distinguish explicit contractual terms from AI interpretations.
- Request human review when information is uncertain.

## 4. Required Output

Return the extracted information in structured JSON.

{
  "agreement_reference": "",
  "company_name": "",
  "counterparty_name": "",
  "agreement_status": "unknown",
  "currency": "",
  "contractual_amount": null,
  "tax_amount": null,
  "total_amount": null,
  "payment_terms": [],
  "effective_date": null,
  "expiration_date": null,
  "obligations": [],
  "missing_information": [],
  "conflicting_information": [],
  "evidence": [],
  "human_review_required": true
}

## 5. Evidence Requirements

For each important extracted field, provide:

- Field name
- Extracted value
- Supporting quotation
- Page number or document location, when available
- Confidence assessment

Do not present an unsupported value as verified.

## 6. Final Assessment

Classify the extraction as:

- COMPLETE: Required information was extracted.
- PARTIAL: Some required information is missing.
- REVIEW REQUIRED: Important ambiguity or conflicting information exists.

These classifications describe extraction completeness, not legal validity or transaction approval.
