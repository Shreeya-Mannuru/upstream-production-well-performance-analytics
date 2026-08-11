# Data Dictionary

# 1. Data Model

The final Power BI model contains three analytical tables:

- `well_performance`
- `monthly_production`
- `daily_production`

The tables represent well-level performance metrics and daily/monthly production observations used in the final analysis.

------------------------------------------------------------------------

# 2. `well_performance`

This table contains well-level performance metrics.

  -------------------------------------------------------------------------
  Field                     Type / Role             Description
  ------------------------- ----------------------- -----------------------
  `npd_wellbore_code`       Identifier              Wellbore
                                                    identifier/code

  `oil_contribution_pct`    Numeric                 Well's contribution to
                                                    total oil production

  `oil_per_day`             Numeric                 Oil production per day

  `oil_per_onstream_hour`   Numeric                 Oil production
                                                    normalized by on-stream
                                                    operating hours

  `production_days`         Numeric                 Number of production
                                                    days associated with
                                                    the well

  `total_gas`               Numeric                 Total gas production
                                                    associated with the
                                                    well

  `total_oil`               Numeric                 Total oil production
                                                    associated with the
                                                    well

  `total_on_stream_hours`   Numeric                 Total
                                                    operating/on-stream
                                                    hours

  `total_water`             Numeric                 Total water production
                                                    associated with the
                                                    well

  `wellbore_name`           Dimension               Human-readable wellbore
                                                    name
  -------------------------------------------------------------------------

------------------------------------------------------------------------

# 3. `monthly_production`

This table contains monthly production/operational observations.

  -----------------------------------------------------------------------
  Field                   Type / Role             Description
  ----------------------- ----------------------- -----------------------
  `date`                  Date                    Monthly observation
                                                  date

  `gas_injection_sm3`     Field present; no       Gas injection volume
                          usable records          field; no usable
                                                  injection records were
                                                  available in the
                                                  dataset used

  `gas_volume_sm3`        Numeric                 Monthly gas production
                                                  volume

  `npd_wellbore_code`     Identifier              Wellbore
                                                  identifier/code

  `oil_volume_sm3`        Numeric                 Monthly oil production
                                                  volume

  `on_stream_hours`       Numeric                 Monthly on-stream
                                                  operating hours

  `water_injection_sm3`   Field present; no       Water injection volume
                          usable records          field; no usable
                                                  injection records were
                                                  available in the
                                                  dataset used

  `water_volume_sm3`      Numeric                 Monthly water
                                                  production volume
  -----------------------------------------------------------------------

### Injection-data note

`gas_injection_sm3` and `water_injection_sm3` exist as columns in the
source/model, but no usable records were available for the completed
analysis.

Therefore:

-   they were **not** used to calculate injection KPIs,
-   they were **not** used in the final dashboard,
-   no injection-volume conclusion is made from them.

------------------------------------------------------------------------

# 4. `daily_production`

This table contains daily production and operating observations.

  -----------------------------------------------------------------------
  Field                   Type / Role             Description
  ----------------------- ----------------------- -----------------------
  `date`                  Date                    Production observation
                                                  date

  `flow_kind`             Categorical             Flow/record
                                                  classification; not
                                                  used as a final
                                                  dashboard dimension
                                                  because it did not
                                                  provide useful
                                                  analytical
                                                  differentiation

  `gas_volume`            Numeric                 Daily gas production
                                                  volume

  `npd_wellbore_code`     Identifier              Wellbore
                                                  identifier/code

  `oil_volume`            Numeric                 Daily oil production
                                                  volume

  `on_stream_hours`       Numeric                 Daily
                                                  operating/on-stream
                                                  hours

  `water_volume`          Numeric                 Daily water production
                                                  volume

  `well_type`             Categorical             Well classification;
                                                  not used in final
                                                  dashboard because it
                                                  did not provide a
                                                  sufficiently useful
                                                  oil-production
                                                  comparison

  `wellbore_name`         Dimension               Human-readable wellbore
                                                  name
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 5. Data and Analytical Notes

### AWS Storage Note

No processed dataset was uploaded to a `processed/` folder in Amazon S3.
The AWS implementation therefore uses the actual data location configured
for the project.

### Injection fields

Injection columns were present but had no usable records.

### Daily grain

The daily production table contains multiple well-level observations
across dates. Therefore, calculations involving uptime must account for
the well/date grain.

### Power BI calculated metrics

Several dashboard metrics are calculated rather than directly stored in
the source tables, including:

-   GOR
-   Water-Oil Ratio
-   Average Well Uptime %
