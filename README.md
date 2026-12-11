# chicheck

A small R prototype for checking the date prefix of a Scottish Community Health Index (CHI) identifier. The repository is called `chicheck`; the package name in `DESCRIPTION` is `checkchi`.

The current `check_chi()` function only compares the day and month fields with upper limits. It does not check the length, checksum or whether the date exists. Do not use it to validate patient identifiers or share identifiers in issues.

## Example

This deliberately invalid placeholder starts with a day field above 31:

```r
checkchi::check_chi("3201000000")
#> [1] FALSE
```

See the [MIT licence](LICENSE.md).
