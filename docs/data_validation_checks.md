# Data Validation Guardrails

To ensure insights are based on high-integrity data, the following validation checks are run at the beginning of the SQL query pack:

1. **Volume Completeness:** Verify that the row count matches expected records exported from the Python cleaning script.
2. **Critical Null Checks:** Audit critical fields (`order_id`, `order_item_total`, `sales`, `profit_per_order`, `delivery_delay`) for null values.
3. **Negative Value Audits:** Verify that financial columns (`sales`, `order_item_total`) do not contain negative values.
4. **Logical Consistency Checks:** Ensure the `is_late_delivery` flag is strictly binary (0 or 1) and matches the logic: `delivery_delay > 0`.
