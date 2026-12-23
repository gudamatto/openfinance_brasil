# Data governance for repository examples

The files under `landing/personal/` are schema and pipeline fixtures only. They must contain synthetic values, never copied customer, employee, or production records.

## Handling rules
- Use reserved example domains such as `example.invalid` for email addresses.
- Use placeholder identifiers and non-routable contact/address values.
- Do not commit production exports, API responses, tokens, credentials, or raw personal data.
- Review Git history separately if real personal data was ever committed. Replacing the current file does not erase earlier Git objects.
- For real Open Finance workloads, store data in access-controlled storage and apply least privilege, retention, encryption, and audit logging.

The sample JSON files are intentionally synthetic and are not suitable for identity verification or financial processing.
