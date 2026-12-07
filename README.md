<!--section="tiktok-ads_transformation_model"-->
# Tiktok Ads dbt Package

This dbt package transforms data from Fivetran's Tiktok Ads connector into analytics-ready tables.

## Resources

- Number of materialized models¹: 31
- Connector documentation
  - [Tiktok Ads connector documentation](https://fivetran.com/docs/connectors/applications/tiktok-ads)
  - [Tiktok Ads ERD](https://fivetran.com/docs/connectors/applications/tiktok-ads#schemainformation)
- dbt package documentation
  - [GitHub repository](https://github.com/fivetran/dbt_tiktok_ads)
  - [dbt Docs](https://fivetran.github.io/dbt_tiktok_ads/#!/overview)
  - [DAG](https://fivetran.github.io/dbt_tiktok_ads/#!/overview?g_v=1)
  - [Changelog](https://github.com/fivetran/dbt_tiktok_ads/blob/main/CHANGELOG.md)
- dbt Core™ supported versions
  - `>=1.10.0, <3.0.0`

## What does this dbt package do?
This package enables you to produce modeled tables, create reports on daily marketing performance, and generate comprehensive data dictionaries. It creates enriched models with metrics focused on spend, clicks, impressions, and conversions across various levels of granularity.

### Output schema
Final output tables are generated in the following target schema:

```
<your_database>.<connector/schema_name>_tiktok_ads
```

### Final output tables

By default, this package materializes the following final tables:

| Table | Description |
| :---- | :---- |
| [tiktok_ads__ad_group_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__ad_group_report.sql) | Represents daily performance aggregated at the ad group level, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with demographic targeting data.<br><br>**Example Analytics Questions:**<ul><li>Which ad groups have the strongest engagement relative to their budget?</li><li>Do certain ad groups dominate impressions within a campaign?</li><li>Are new ad groups ramping up as expected after launch?</li></ul> |
| [tiktok_ads__campaign_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__campaign_report.sql) | Represents daily performance aggregated at the campaign level, including `spend`, `clicks`, `impressions`, and `conversions`.<br><br>**Example Analytics Questions:**<ul><li>Which campaigns are most efficient in terms of cost per conversion?</li><li>Are paused or limited-status campaigns still accruing impressions?</li><li>Which campaigns contribute most to overall spend or conversions?</li></ul> |
| [tiktok_ads__campaign_country_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__campaign_country_report.sql) | Represents daily performance aggregated at the campaign level by country, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with geographic context.<br><br>**Example Analytics Questions:**<ul><li>Which countries are delivering the highest return on ad spend for each campaign?</li><li>Are there seasonal performance variations by geographic region?</li></ul> |
| [tiktok_ads__campaign_age_gender_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__campaign_age_gender_report.sql) | Represents daily performance at the campaign level for each audience age range and gender combination, including `spend`, `clicks`, `impressions`, and `conversions`. The model splits each age range into `min_age` and `max_age`.<br><br>**Example Analytics Questions:**<ul><li>Which age and gender segments convert best for each campaign?</li><li>Does the gender mix of conversions change across age ranges?</li></ul> |
| [tiktok_ads__advertiser_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__advertiser_report.sql) | Represents daily performance aggregated at the advertiser level (equivalent to account level), including `spend`, `clicks`, `impressions`, and `conversions`.<br><br>**Example Analytics Questions:**<ul><li>How does performance compare across different accounts by account manager?</li><li>Are currency fluctuations affecting results across markets?</li></ul> |
| [tiktok_ads__ad_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__ad_report.sql) | Represents daily performance at the individual ad level, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with demographic targeting data.<br><br>**Example Analytics Questions:**<ul><li>Which ad creatives are driving the lowest cost per click?</li><li>Do expanded text ads perform better than responsive search ads?</li><li>How do performance trends change after refreshing ad copy?</li></ul> |
| [tiktok_ads__url_report](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/tiktok_ads__url_report.sql) | Represents daily performance of URLs at the ad level, including `spend`, `clicks`, `impressions`, and `conversions`, enriched with ad context and demographic targeting data.<br><br>**Example Analytics Questions:**<ul><li>Which landing pages are driving the highest conversion rates?</li><li>Are certain URLs performing better with specific ad creative combinations?</li></ul> |

¹ Each Quickstart transformation job run materializes these models if all components of this data model are enabled. This count includes all staging, intermediate, and final models materialized as `view`, `table`, or `incremental`.

---

## Visualizations
Many of the above reports are now configurable for [visualization via Streamlit](https://github.com/fivetran/streamlit_ad_reporting). Check out some [sample reports here](https://fivetran-ad-reporting.streamlit.app/ad_performance).

<p align="center">
  <a href="https://fivetran-ad-reporting.streamlit.app/ad_performance">
    <img src="https://raw.githubusercontent.com/fivetran/dbt_tiktok_ads/main/images/streamlit_example.png" alt="Fivetran Ad Reporting Streamlit App" width="100%">
  </a>
</p>

## Prerequisites
To use this dbt package, you must have the following:

- At least one Fivetran Tiktok Ads connection syncing data into your destination.
- A **BigQuery**, **Snowflake**, **Redshift**, **PostgreSQL**, **Databricks**, or **DuckDB** destination, or a Fivetran **Managed Data Lake Service (MDLS)** destination with [Lake Compute](https://docs.getdbt.com/docs/lake-compute) enabled (requires dbt v2).

## How do I use the dbt package?
You can either add this dbt package in the Fivetran dashboard or import it into your dbt project:

- To add the package in the Fivetran dashboard, follow our [Quickstart guide](https://fivetran.com/docs/transformations/data-models/quickstart-management).
- To add the package to your dbt project, follow the setup instructions in the dbt package's [README file](https://github.com/fivetran/dbt_tiktok_ads/blob/main/README.md#how-do-i-use-the-dbt-package) to use this package.

<!--section-end-->

### Install the package (skip if also using the `ad_reporting` combo package)
Include the following tiktok_ads package version in your `packages.yml` file _if_ you are not also using the upstream [Ad Reporting combination package](https://github.com/fivetran/dbt_ad_reporting):
> TIP: Check [dbt Hub](https://hub.getdbt.com/) for the latest installation instructions or [read the dbt docs](https://docs.getdbt.com/docs/package-management) for more information on installing packages.

```yaml
packages:
  - package: fivetran/tiktok_ads
    version: [">=1.8.0", "<1.9.0"]

```
> All required sources and staging models are now bundled into this transformation package. Do not include `fivetran/tiktok_ads_source` in your `packages.yml` since this package has been deprecated.

#### Databricks Dispatch Configuration
If you are using a Databricks destination with this package you will need to add the below (or a variation of the below) dispatch configuration within your `dbt_project.yml`. This is required in order for the package to accurately search for macros within the `dbt-labs/spark_utils` then the `dbt-labs/dbt_utils` packages respectively.
```yml
dispatch:
  - macro_namespace: dbt_utils
    search_order: ['spark_utils', 'dbt_utils']
```

### Define database and schema variables
#### Option A: Single connection
By default, this package runs using your destination and the `tiktok_ads` schema. If this is not where your TikTok Ads data is (for example, if your TikTok Ads schema is named `tiktok_ads_fivetran`), add the following configuration to your root `dbt_project.yml` file:

```yml
vars:
    tiktok_ads_database: your_destination_name
    tiktok_ads_schema: your_schema_name
```

#### Option B: Union multiple connections
If you have multiple TikTok Ads connections in Fivetran and would like to use this package on all of them simultaneously, we have provided functionality to do so. For each source table, the package will union all of the data together and pass the unioned table into the transformations. The `source_relation` column in each model indicates the origin of each record.

To use this functionality, you will need to set the `tiktok_ads_sources` variable in your root `dbt_project.yml` file:

```yml
# dbt_project.yml

vars:
  tiktok_ads:
    tiktok_ads_sources:
      - database: connection_1_destination_name # Required
        schema: connection_1_schema_name # Required
        name: connection_1_source_name # Required only if following the step in the following subsection

      - database: connection_2_destination_name
        schema: connection_2_schema_name
        name: connection_2_source_name
```

> Previous versions of this package employed two separate, mutually exclusive variables for unioning: `tiktok_ads_union_schemas` and `tiktok_ads_union_databases`. While these variables are still supported, `tiktok_ads_sources` is the recommended variable to configure.

#### Optional: Incorporate unioned sources into DAG

If you use [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore) and are unioning multiple TikTok Ads connections, you can define your sources in a property `.yml` file, [using this as a template](https://github.com/fivetran/dbt_tiktok_ads/blob/main/models/staging/src_tiktok_ads.yml). Set the variable `has_defined_sources: true` under the TikTok Ads namespace in your `dbt_project.yml`. Otherwise, your TikTok Ads connections won't appear in your DAG. See the `union_connections` macro [documentation](https://github.com/fivetran/dbt_fivetran_utils/tree/releases/v0.4.latest#optional-union-connections-defined-sources-configuration) for full configuration details.

### (Optional) Additional configurations

<details open><summary>Expand/Collapse details</summary>

#### Disable the Age and Gender Report
This package uses the `campaign_age_gender_report` table to build `tiktok_ads__campaign_age_gender_report`. If you don't sync this report from your TikTok Ads connection, disable this model by adding the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    tiktok_ads__using_campaign_age_gender_report: False # True by default
```

#### Disable Country Reports
This package leverages the `campaign_country_report` table to help report on ad and campaign performance by country/geographic region level. However, if you are not actively syncing this report from your TikTok Ads connection, you may disable the transformations for the `campaign_country_report` by adding the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    tiktok_ads__using_campaign_country_report: False # True by default
```

#### Disable Location Enrichment
This package leverages the `location` table to enrich the `tiktok_ads__campaign_country_report` with geographic region attributes (`country_name`, `parent_location_id`, and `has_support_below_18`). If you are not syncing the `location` table from your TikTok Ads connection, you may disable the location join and the related columns by adding the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    tiktok_ads__using_location: False # True by default
```

#### Disable Smart+ Ads Enrichment
This package leverages the `creative_history` table to resolve ad-level attributes (`ad_name`, `advertiser_id`, `campaign_id`, `ad_group_id`) for TikTok Smart+ ads within `tiktok_ads__ad_report`, `tiktok_ads__advertiser_report`, and `tiktok_ads__url_report`, since Smart+ ads are synced to `creative_history` rather than `ad_history`. If you are not syncing the `creative_history` table from your TikTok Ads connection, you may disable this enrichment by adding the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    tiktok_ads__using_creative_history: False # True by default
```

Within `tiktok_ads__url_report`, the landing page URL fields for Smart+ ads are additionally resolved via the `smart_plus_ad_history` table, joined through `creative_history.smart_plus_ad_id`. This is controlled independently, since you may sync `creative_history` without syncing `smart_plus_ad_history` (or vice versa). If you are not syncing `smart_plus_ad_history`, Smart+ ads are left out of `tiktok_ads__url_report` entirely, since there's no URL data to report on for them -- they still resolve normally in `tiktok_ads__ad_report` and `tiktok_ads__advertiser_report`. You may disable this enrichment by adding the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    tiktok_ads__using_smart_plus_ad_history: False # True by default
```

#### Disable the URL null filter
By default, the `tiktok_ads_url_report` model will filter out records where the URL is null. If you would like to include these records in your final model, you may disable this filter by adding the following variable configuration to your root `dbt_project.yml` file:
```yml
vars:
    ad_reporting__url_report__using_null_filter: False # True by default
```

#### Passing Through Additional Metrics
By default, this package will select `clicks`, `impressions`, `spend` , `conversion`, `real_time_conversion`, `total_purchase_value`, and `total_sales_lead_value` from the source reporting tables to store into the staging models. If you would like to pass through additional metrics to the staging models, add the below configurations to your `dbt_project.yml` file. These variables allow for the pass-through fields to be aliased (`alias`) if desired, but not required. Use the below format for declaring the respective pass-through variables:

> IMPORTANT: Make sure to exercise due diligence when adding metrics to these models. The metrics added by default (clicks, impressions, spend, and various conversion metrics) have been vetted by the Fivetran team, maintaining this package for accuracy. There are metrics included within the source reports, such as metric averages, which may be inaccurately represented at the grain for reports created in this package. You must ensure that whichever metrics you pass through are appropriate to aggregate at the respective reporting levels in this package.
>
> `tiktok_ads__campaign_age_gender_report` keeps the `CAMPAIGN_AGE_GENDER_REPORT` grain. If you roll it up by age or gender, sum additive metrics only, such as `result`. Summed ratio fields, such as `ctr`, `cpm`, `cost_per_result`, or any `*_rate` field, are incorrect. Calculate those from the summed metrics instead.

```yml
vars:
    tiktok_ads__ad_group_hourly_passthrough_metrics: 
      - name: "new_custom_field"
        alias: "custom_field"
      - name: "my_other_field"
    tiktok_ads__ad_hourly_passthrough_metrics:
      - name: "this_field"
    tiktok_ads__campaign_country_report_passthrough_metrics:
      - name: "unique_string_field"
        alias: "field_id"
    tiktok_ads__campaign_age_gender_report_passthrough_metrics:
      - name: "result"
    tiktok_ads__campaign_hourly_passthrough_metrics:
      - name: "unique_string_field"
        alias: "field_id"
```

#### Change the build schema
By default, this package builds the TikTok Ads staging models (12 views, 12 tables) within a schema titled (`<target_schema>` + `_stg_tiktok_ads`) and the final TikTok Ads models (7 tables) within a schema titled (`<target_schema>` + `_tiktok_ads`) in your target database. If this is not where you would like your modeled TikTok data to be written to, add the following configuration to your `dbt_project.yml` file:

```yml
# dbt_project.yml
models:
    tiktok_ads:
      +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
      staging:
        +schema: my_new_schema_name # Leave +schema: blank to use the default target_schema.
```

#### Change the source table references
If an individual source table has a different name than the package expects, add the table name as it appears in your destination to the respective variable. This is not available when running the package on multiple unioned connections.

> IMPORTANT: See this project's [`dbt_project.yml`](https://github.com/fivetran/dbt_tiktok_ads/blob/main/dbt_project.yml) variable declarations to see the expected names.

```yml
vars:
    tiktok_ads_<default_source_table_name>_identifier: your_table_name 
```

#### Source casing for case-sensitive destinations
By default, the package applies case-insensitive comparisons when resolving `source_relation` values. If your destination is case-sensitive and you want downstream transformations to respect the exact casing of your source database and schema names, set the following variable:

```yml
vars:
    fivetran_using_source_casing: true
```

</details>

### (Optional) Orchestrate your models with Fivetran Transformations for dbt Core™
<details><summary>Expand for more details</summary>
<br>

Fivetran offers the ability for you to orchestrate your dbt project through [Fivetran Transformations for dbt Core™](https://fivetran.com/docs/transformations/dbt#transformationsfordbtcore). Learn how to set up your project for orchestration through Fivetran in our [Transformations for dbt Core setup guides](https://fivetran.com/docs/transformations/dbt/setup-guide#transformationsfordbtcoresetupguide).

</details>

## Does this package have dependencies?
This dbt package is dependent on the following dbt packages. These dependencies are installed by default within this package. For more information on the following packages, refer to the [dbt hub](https://hub.getdbt.com/) site.
> IMPORTANT: If you have any of these dependent packages in your own `packages.yml` file, we highly recommend that you remove them from your root `packages.yml` to avoid package version conflicts.

```yml
packages:
    - package: fivetran/fivetran_utils
      version: [">=0.4.0", "<0.5.0"]

    - package: dbt-labs/dbt_utils
      version: [">=1.0.0", "<2.0.0"]

    - package: dbt-labs/spark_utils
      version: [">=0.3.0", "<0.4.0"]
```
<!--section="tiktok-ads_maintenance"-->
## How is this package maintained and can I contribute?

### Package Maintenance
The Fivetran team maintaining this package only maintains the [latest version](https://hub.getdbt.com/fivetran/tiktok_ads/latest/) of the package. We highly recommend you stay consistent with the latest version of the package and refer to the [CHANGELOG](https://github.com/fivetran/dbt_tiktok_ads/blob/main/CHANGELOG.md) and release notes for more information on changes across versions.

### Contributions
A small team of analytics engineers at Fivetran develops these dbt packages. However, the packages are made better by community contributions.

We highly encourage and welcome contributions to this package. Learn how to contribute to a package by reading the guidelines in our [CONTRIBUTING.md](https://github.com/fivetran/dbt_tiktok_ads/blob/main/CONTRIBUTING.md) document.

#### Contributors
We thank [everyone](https://github.com/fivetran/dbt_tiktok_ads/graphs/contributors) who has taken the time to contribute. Each PR, bug report, and feature request has made this package better and is truly appreciated.

A special thank you to [Seer Interactive](https://www.seerinteractive.com/?utm_campaign=Fivetran%20%7C%20Models&utm_source=Fivetran&utm_medium=Fivetran%20Documentation), who we closely collaborated with to introduce native conversion support to our Ad packages.

<!--section-end-->

## Are there any resources available?
- If you have questions or want to reach out for help, see the [GitHub Issue](https://github.com/fivetran/dbt_tiktok_ads/issues/new/choose) section to find the right avenue of support for you.
- If you would like to provide feedback to the dbt package team at Fivetran or would like to request a new dbt package, fill out our [Feedback Form](https://www.surveymonkey.com/r/DQ7K7WW).