# List tags associated with a feature

List tags associated with a feature

## Usage

``` r
available_tags(feature)
```

## Arguments

- feature:

  feature to retrieve

## Value

A data frame with `Key` and `Value` columns from the English
OpenStreetMap Wiki Map Features page.

## Details

The table covers tags documented on the Map Features page. Other tags
beyond that exists in the OpenStreetMap data base and can be used in
[`add_osm_features()`](https://docs.ropensci.org/osmdata/reference/add_osm_features.md)
to query key-value.

## Note

requires internet access

## References

<https://wiki.openstreetmap.org/wiki/Map_Features>

## See also

Other osminfo:
[`available_features()`](https://docs.ropensci.org/osmdata/reference/available_features.md)

## Examples

``` r
if (FALSE) { # \dontrun{
available_tags ("aerialway")
} # }
```
