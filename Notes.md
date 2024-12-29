# Duplicate OFX FITIDs

Kiwibank OFX FITIDs are not unique.

## Explanation:

Transactions appear in the order they occur and are processed out of order. The system generates IDs based on the "Processed" date in the format YYYYMMDD.X, where YYYYMMDD corresponds to the Processed date and X is a sequence number. IDs are assigned sequentially for transactions processed on the same date.

However, the sequence resets if transactions with different Processed dates are interspersed. This can result in duplicate IDs.

## Example:

| Purchased  | Processed  | Transaction   | ID         | Note                |
| ---------- | ---------- | ------------- | ---------- | ------------------- |
| 2024/01/01 | 2024/01/05 | Transaction 1 | 20240105.1 |                     |
| 2024/01/02 | 2024/01/05 | Transaction 2 | 20240105.2 |                     |
| 2024/01/02 | 2024/01/03 | Transaction 3 | 20240103.1 | Resets the sequence |
| 2024/01/03 | 2024/01/05 | Transaction 4 | 20240105.1 | Duplicate ID        |

As a result, IDs are not guaranteed to be unique across all transactions.