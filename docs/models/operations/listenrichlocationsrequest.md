# ListEnrichLocationsRequest


## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `address`                                            | *Optional[str]*                                      | :heavy_minus_sign:                                   | The address to geocode, as one line of text          |
| `address1`                                           | *Optional[str]*                                      | :heavy_minus_sign:                                   | The street address to geocode                        |
| `address2`                                           | *Optional[str]*                                      | :heavy_minus_sign:                                   | The second line of the street address                |
| `city`                                               | *Optional[str]*                                      | :heavy_minus_sign:                                   | The city of the address                              |
| `connection_id`                                      | *str*                                                | :heavy_check_mark:                                   | ID of the connection                                 |
| `country`                                            | *Optional[str]*                                      | :heavy_minus_sign:                                   | The country of the address                           |
| `country_code`                                       | *Optional[str]*                                      | :heavy_minus_sign:                                   | The ISO 3166-1 alpha-2 country code of the address   |
| `latitude`                                           | *Optional[float]*                                    | :heavy_minus_sign:                                   | The latitude to reverse geocode, in decimal degrees  |
| `longitude`                                          | *Optional[float]*                                    | :heavy_minus_sign:                                   | The longitude to reverse geocode, in decimal degrees |
| `postal_code`                                        | *Optional[str]*                                      | :heavy_minus_sign:                                   | The postal code of the address                       |
| `region`                                             | *Optional[str]*                                      | :heavy_minus_sign:                                   | The region, state or province of the address         |
| `region_code`                                        | *Optional[str]*                                      | :heavy_minus_sign:                                   | The region code of the address                       |