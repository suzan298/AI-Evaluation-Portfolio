# Annotation Guidelines

## Scope

Classify synthetic customer support messages using one or more labels. Assign every label supported by the text without inferring unstated problems.

In the CSV file, separate multiple labels with `|`.

## Label Definitions

| Label | Assign when | Do not assign when |
|---|---|---|
| `Delivery` | A delivery is late, missing or returned, or the outer packaging is damaged. | The only problem is a wrong or defective item. |
| `Refund` | The customer requests, asks about, confirms or disputes a refund. | No refund or return of money is mentioned. |
| `Product Quality` | A product is broken, damaged, defective, torn, cracked or stops working. | Only the packaging is damaged, or the size or color is incorrect. |
| `Order Accuracy` | The item, color, size or quantity differs from the original order. | The correct item is only late or damaged. |
| `Customer Service` | The message contains feedback about support, including helpfulness, rudeness, refusal to assist or lack of response. | The customer reports a problem without mentioning support. |
| `Technical Issue` | A website or app malfunctions, such as a crash, error, broken link or technical failure that prevents an action. | Only a refund amount is incorrect, or a refund is refused without evidence of a technical malfunction. |

## Decision Rules

1. Read the entire message before assigning labels.
2. Assign all applicable labels based on explicit textual evidence.
3. Include both positive and negative customer support feedback.
4. Assign `Delivery` for damaged outer packaging. Add `Product Quality` only when the product itself is explicitly damaged.
5. Assign `Refund` when a refund is the subject of a support interaction.
6. Assign `Technical Issue` when an app or website malfunction prevents the customer from submitting a refund request.
7. Do not assign `Delivery` for a wrong item unless a separate delivery problem is mentioned.
8. Write one short English summary without adding facts or assuming gender.
9. Flag ambiguous or out-of-scope messages for review instead of forcing a label.

## Classification Examples

| Message | Labels |
|---|---|
| I ordered a blue shirt, but I received a red one. | `Order Accuracy` |
| My order is a week late, and I want my money back. | `Delivery\|Refund` |
| My order arrived on time, but the screen was broken. | `Product Quality` |
| Your support agent was rude when I asked about my refund. | `Customer Service\|Refund` |
| The headphones arrived broken and the app will not let me submit a refund request. | `Product Quality\|Technical Issue\|Refund` |

## Quality Control Checklist

- Every assigned label has explicit textual evidence.
- No applicable labels are missing.
- No unsupported labels have been added.
- Quantities, sizes, colors and actions are accurately represented.
- Summaries reflect the original messages.
- Label names match the predefined schema.
- Multiple labels are separated by `|`.

## Ambiguity Handling

When a message is unclear:

- Review the complete message again.
- Refer to the label definitions and decision rules.
- Avoid unsupported assumptions.
- Document the reasoning behind the classification.
- Flag unresolved cases for further review.