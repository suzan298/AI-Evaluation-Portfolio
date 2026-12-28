# 001 — Customer Support Ticket Classification

## Project Overview

A structured data annotation project focused on single-label
and multi-label classification of customer support tickets
using predefined annotation guidelines.

The project demonstrates manual label assignment,
evidence-based classification, and annotation quality review.

## Dataset Summary

| Attribute        | Description                              |
| ---------------- | ---------------------------------------- |
| Task Type        | Text Classification                      |
| Classification   | Single-label & Multi-label               |
| Dataset Size     | 50 tickets                               |
| Language         | English                                  |
| Data Source      | Synthetic, generated using ChatGPT       |
| Number of Labels | 6                                        |
| Annotation       | Manually performed by the project author |
| Output Format    | CSV                                      |

## My Contribution

The synthetic customer support tickets were generated
using ChatGPT. I manually classified the tickets by
assigning appropriate labels according to the
predefined annotation guidelines.

My contribution includes:

- Manual text classification.
- Single-label and multi-label annotation.
- Applying classification guidelines.
- Identifying relevant evidence within each ticket.
- Reviewing label accuracy and consistency.
- Documenting annotation decisions.

## Label Schema

| Label            | Definition                                          |
| ---------------- | --------------------------------------------------- |
| Delivery         | Delayed or returned shipments, or damaged packaging |
| Refund           | Refund requests, status or related issues           |
| Product Quality  | Damaged or defective products                       |
| Order Accuracy   | Incorrect items, sizes, colors or quantities        |
| Customer Service | Support feedback, praise or lack of response        |
| Technical Issue  | Website or application malfunctions                 |

## Annotation Workflow

1. Review the annotation guidelines.
2. Read each customer support ticket.
3. Identify relevant evidence within the text.
4. Manually assign all applicable labels.
5. Write a concise ticket summary.
6. Review annotations for accuracy and consistency.

## Annotation Example

**Ticket:**

My package arrived late, and the items inside were
damaged. I want a refund.

**Assigned Labels:**

`Delivery | Product Quality | Refund`

**Rationale:**

The ticket contains three explicit issues:
a delivery delay, damaged products, and a refund request.

## Quality Assurance

The quality review focuses on:

- Label accuracy.
- Annotation consistency.
- Missing or unnecessary labels.
- Ambiguous classification cases.
- Summary relevance.

Review decisions are documented in
`quality_review.md`.

## Project Structure

- `dataset.csv` — Manually annotated dataset.
- `annotation_guidelines.md` — Label definitions and decision rules.
- `quality_review.md` — Quality review documentation.

## Skills Demonstrated

- Data Annotation
- Multi-label Text Classification
- Guideline Interpretation
- Quality Assurance
- Evidence-based Classification
- Ambiguity Resolution

## Limitations

This project uses a small synthetic dataset generated
with ChatGPT for training purposes.

The annotations have not been independently validated,
and inter-annotator agreement has not been measured.
