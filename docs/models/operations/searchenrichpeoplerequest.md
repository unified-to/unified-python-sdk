# SearchEnrichPeopleRequest


## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `company_domain`                       | *Optional[str]*                        | :heavy_minus_sign:                     | People at the company with this domain |
| `connection_id`                        | *str*                                  | :heavy_check_mark:                     | ID of the connection                   |
| `limit`                                | *Optional[float]*                      | :heavy_minus_sign:                     | The most results to return             |
| `offset`                               | *Optional[float]*                      | :heavy_minus_sign:                     | How many results to skip               |
| `query`                                | *Optional[str]*                        | :heavy_minus_sign:                     | A keyword or name to match             |
| `title`                                | *Optional[str]*                        | :heavy_minus_sign:                     | Job titles, comma-separated            |