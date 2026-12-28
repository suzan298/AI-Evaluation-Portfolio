# Quality Review

## Scope

The tickets are synthetic and were generated with ChatGPT.
I manually classified them according to the annotation
guidelines.

The first 20 tickets were reviewed with guidance, followed
by an AI-assisted consistency review of the full dataset.

No independent annotator reviewed the dataset, and
inter-annotator agreement was not measured.

## Decisions

| ID  | Decision                                                                                                  |
| --- | --------------------------------------------------------------------------------------------------------- |
| 003 | A wrong item is `Order Accuracy`, not `Delivery`. A refund request is also present.                       |
| 006 | Late delivery and a damaged box. Product damage is not stated, so `Product Quality` is not assigned.      |
| 009 | A refund was received and support was praised, so both labels apply.                                      |
| 010 | Wrong item and no support response, so both labels apply.                                                 |
| 015 | An incorrect refund amount is a `Refund` issue. No technical malfunction is stated.                       |
| 016 | The order arrived on time, so only `Product Quality` is assigned.                                         |
| 036 | `Customer Service` and `Refund` apply. The agent was rude when asked about the refund.                    |
| 040 | Broken headphones and a blocked refund request support `Product Quality`, `Technical Issue` and `Refund`. |

## Review Checklist

- Every label has explicit textual evidence.
- No labels are missing from multi-issue tickets.
- Quantities, sizes, colors and who performed each action are correct.
- Summaries are faithful to the original text.
- Label names are consistent and separated by `|`.

## Limitations and Next Steps

The dataset is synthetic and small, and the review is not independent. Next, a second annotator could label a sample, resolve disagreements and record an agreement score.
