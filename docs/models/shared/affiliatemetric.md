# AffiliateMetric


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `currency`                                                                         | *Optional[str]*                                                                    | :heavy_minus_sign:                                                                 | Currency of monetary metrics (REVENUE, COMMISSION)                                 |
| `type`                                                                             | [Optional[shared.AffiliateMetricType]](../../models/shared/affiliatemetrictype.md) | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `value`                                                                            | *Optional[float]*                                                                  | :heavy_minus_sign:                                                                 | Rates (COMMISSION_RATE, ENGAGEMENT_RATE) are percentages, e.g. 22.5 for 22.5%      |