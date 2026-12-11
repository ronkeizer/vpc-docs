# Censored data

The `vpc_cens()` function can be used to create a VPC for the probability of left- or right-censoring such as in the case of data being lower than the lower limit of quantification (&lt;LLOQ) or being above the upper limit of quantification (&gt;ULOQ).

There is no need to add a variable to the dataset to flag the censored cases, the function only requires the `lloq` or `uloq`. Make sure you set the censored cases to any value below `lloq` or above `uloq`, respectively.

_Note: do **not** set the values exactly at the limit, since then these values will be assumed to be actually measured at the limit._

_Note: missing values (`NA`) are **not** treated as censored. Records with a missing dependent variable are removed with a warning. To count a value as censored, supply a value below `lloq` (or above `uloq`)._

The example below artificially induces an LLOQ of 30 for the example dataset, and generates a VPC for the probability of left-censoring.

    vpc_cens(sim = simple_data$sim, obs = simple_data$obs, lloq = 30)

The vpc for the uncensored (continuous) data will show the censoring limit as a horizontal line, and will also visualize the uncensored simulated data below `lloq` or above `uloq`:

    vpc(sim = simple_data$sim, obs = simple_data$obs, lloq = 30)

Observed percentiles that fall within the censored part of the distribution are not shown. The lower and upper observed percentile lines are drawn separately, so a censored lower percentile in a bin does not hide the upper one.

## Stratification

`vpc_cens()` supports faceting with `stratify`, and coloring with `stratify_color`. With `stratify_color`, the observed fraction and simulated confidence interval are calculated per color stratum and drawn in separate colors:

    vpc_cens(sim = sim, obs = obs, lloq = 5, stratify_color = "dose")

Bins can also be determined per stratum with `bin_by_strata = TRUE`, see [Binning](binning.md).

## Censored values in the vpcdb object

In the vpcdb object (`vpcdb = TRUE`), censored values are returned as `NA` in `obs$dv`, as in vpc 1.2.4 and earlier. Simulated values in `sim$dv` are only censored (and returned as `NA`) for prediction- or reference-corrected VPCs. Otherwise they are kept as is: `vpc()` uses them for the prediction intervals, and `vpc_cens()` calculates the fraction below/above the limit from them. Censored observations are not drawn by `plot_vpc()`, and the `log_y` floor (`log_y_min`) does not apply to them.

    db <- vpc(sim = simple_data$sim, obs = simple_data$obs, lloq = 30, vpcdb = TRUE)
    sum(is.na(db$obs$dv))  # number of censored observations

Since missing values are removed with a warning (see above), an `NA` in `obs$dv` of the vpcdb always means a censored value.

_Note: vpc 1.3.5 to 1.3.10 returned censored values as `-Inf` (below `lloq`) or `Inf` (above `uloq`) instead of `NA`. Internally, censored values are still represented that way, also after prediction- or reference-correction._

`quantile_cens()` follows the same conventions: `-Inf`/`Inf` (and values beyond `limit`) are censored, and `NA` is ignored.
