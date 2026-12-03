# BYO restaurants and corkage fees by city (findbyo)

How many restaurants in each city let you bring your own wine or beer (BYO),
and what they charge for corkage. One row per city, 28 cities across
Australia, New Zealand and 14 international cities.

Source: [findbyo.com](https://findbyo.com), the community map of BYO
restaurants. The live version of this table is at
[findbyo.com/byo-data](https://findbyo.com/byo-data/), refreshed with every
site update; this copy was taken on the date in the commit/version history.

## Columns

| Column | Meaning |
|---|---|
| city, country | City and ISO country code |
| byo_restaurants | BYO venues findbyo lists in the city |
| corkage_listed | Venues with a known corkage fee |
| free_corkage | Venues that charge no corkage |
| avg_corkage_where_charged | Mean fee among venues that charge, in `currency` |
| median_corkage_where_charged | Median fee among venues that charge |
| currency | ISO currency of the fee columns |
| wine_only | Venues where BYO is wine only |
| beer_allowed | Venues that allow BYO beer |
| not_byo_venues_tracked | Restaurants findbyo lists as not BYO |
| findbyo_url | The city page with every venue |

Fees are per bottle for most venues; some charge per person or per glass,
and the venue pages say which. Corkage changes often: check the venue page
or call ahead before relying on a single figure.

## License

CC BY 4.0. Credit "findbyo (findbyo.com)" with a link to
https://findbyo.com/byo-data/.
