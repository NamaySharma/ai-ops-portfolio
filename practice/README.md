# Practice

n8n course exercises I'm using to learn. These are separate from the portfolio projects listed in the [main README](../README.md).

## Order webhook processor

**File:** `order-webhook-processor.json`

Receives a new order, checks that it's complete, and replies with the result.

```
Order arrives → Required fields there? ─ yes → Process order → Reply "accepted" (200)
                                       └ no ─→ Reply "error" (400)
```

1. A webhook (a web address that waits for data) receives the order. The sender needs an API key.
2. The workflow checks for `order_id`, `customer_id` and `total`.
3. If all three are there, it passes the order to a second workflow for processing, then replies with the result.
4. If any are missing, it replies with an error that lists the required fields.

**To run it,** you need your own API key credential in n8n and the second workflow, "Section 2 - Process Order (Sub-workflow)", which isn't included here.

## Security note

The original export had an API key inside its pinned test data. I removed the key and the rest of the pinned data before committing the file. The lesson is in the [failure log](../progress-and-failure-log/failure-log.md).
