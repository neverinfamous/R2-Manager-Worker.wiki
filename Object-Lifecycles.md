# Object Lifecycle Management

Object Lifecycle Management allows you to automatically manage the lifecycle of objects in your R2 buckets. You can configure rules to automatically delete objects or transition them to Infrequent Access storage after a specified period.

## Overview

Lifecycle rules help you:

- **Reduce storage costs** by transitioning infrequently accessed objects to cheaper storage classes (33% savings with Infrequent Access)
- **Automate cleanup** by automatically deleting temporary files, logs, or outdated data
- **Maintain compliance** by ensuring data retention policies are enforced automatically

## Accessing Lifecycle Rules

1. Navigate to your bucket list
2. Click the **Lifecycle** button on any bucket (available in both list and grid view)
3. The Lifecycle Rules panel will open showing existing rules

## Creating a Lifecycle Rule

1. Click **Add Rule** in the Lifecycle Rules panel
2. Enter a **Rule ID** (unique identifier for the rule)
3. Select the **Rule Type**:
   - **Expiration** - Delete objects after the specified number of days
   - **Transition to Infrequent Access** - Move objects to cheaper storage (33% savings)
4. Enter the number of **days** after which the action should occur
5. Optionally, specify a **Prefix** to limit the rule to specific objects (e.g., `logs/` or `temp/`)
6. Click **Create Rule**

## Rule Types

### Expiration Rules

Expiration rules automatically delete objects after a specified number of days. Use these for:

- Temporary files
- Log files that are no longer needed
- Cache or build artifacts
- Data with regulatory retention limits

### Transition Rules

Transition rules move objects to Infrequent Access (IA) storage class after a specified period. Benefits:

- **33% cost savings** compared to standard storage
- Same durability and availability
- Ideal for data accessed less than once per month

> **Note**: Infrequent Access storage has slightly higher retrieval costs. Use for data that is rarely accessed but must be retained.

## Managing Existing Rules

### Enable/Disable Rules

Click the **Enabled/Disabled** toggle on any rule to temporarily disable it without deleting the configuration.

### Delete Rules

Click **Delete** on any rule to permanently remove it. A confirmation dialog will appear.

## Prefix Filtering

Lifecycle rules can target specific objects using prefix filters:

| Prefix  | Matches                                        |
| ------- | ---------------------------------------------- |
| `logs/` | All objects starting with `logs/`              |
| `temp-` | Objects like `temp-file.txt`, `temp-data.json` |
| `2024/` | Objects in the `2024/` folder                  |
| (empty) | All objects in the bucket                      |

## Best Practices

1. **Start with longer retention periods** and adjust based on actual usage patterns
2. **Use prefixes** to organize data and apply different rules to different categories
3. **Test rules on non-critical data** before applying to production buckets
4. **Monitor storage costs** in the Metrics Dashboard to verify savings
5. **Document your rules** for team reference and compliance audits

## API Reference

### GET `/api/lifecycle/{bucket}`

Retrieve lifecycle rules for a bucket.

**Response:**

```json
{
  "success": true,
  "result": {
    "rules": [
      {
        "id": "expire-logs",
        "enabled": true,
        "conditions": { "prefix": "logs/" },
        "deleteObjectsTransition": {
          "condition": { "type": "Age", "maxAge": 2592000 }
        }
      }
    ]
  }
}
```

### PUT `/api/lifecycle/{bucket}`

Set lifecycle rules for a bucket (replaces all existing rules).

**Request Body:**

```json
{
  "rules": [
    {
      "id": "transition-archive",
      "enabled": true,
      "conditions": { "prefix": "archive/" },
      "storageClassTransitions": [
        {
          "condition": { "type": "Age", "maxAge": 2592000 },
          "storageClass": "InfrequentAccess"
        }
      ]
    }
  ]
}
```

> **Note**: `maxAge` is specified in seconds (e.g., 2592000 = 30 days)

## Limitations

- Maximum of 1000 lifecycle rules per bucket
- Rules apply to new and existing objects
- Transition and expiration happen within 24 hours of the age condition being met
- Suffix filtering is not currently supported

## Related

- **[Bucket Management](Bucket-Management)** - Create and manage buckets
- **[Metrics Dashboard](Metrics-Dashboard)** - Monitor storage usage and costs
- **[S3 Import](S3-Import)** - Migrate data from AWS S3
