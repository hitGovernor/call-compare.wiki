The following analytics events are tracked as part of the user experience. Data is used explicitly to measure and understand feature utilization.

### Events

| Event Name | Description | Custom Properties |
| --- | --- | --- |
| compare | Tracked for each row comparison completed as part of a single form submit | compare_count_total<br>compare_count_exact<br>compare_count_exists<br>compare_count_left-only<br>compare-count_right-only |
| form-submit | Tracked on submit of the comparison form | form_name |
| form-reset | Tracked when the "Reset Form" CTA is clicked | form_name |
| download | Tracked if the "Download Results (csv)" option is checked on form submit | form_name |
| legend-show | Tracked when a filter option is checked to either show a specific result type | legend_category |
| legend-hide | Tracked when a filter option is checked to either hide a specific result type | legend_category |

### Custom Properties

| Custom Property | Description | Type |
| --- | --- | --- |
| compare_count_total | Total parameter compare count for each individual row comparison | Number |
| compare_count_exact | Count of "exact" matches for each individual row comparison | Number |
| compare_count_exists | Count of "exists" matches for each individual row comparison | Number |
| compare_count_left-only | Count of "left-only" matches for each individual row comparison | Number |
| compare-count_right-only | Count of "right-only" matches for each individual row comparison | Number |
| form_name | Name of form for any form-related tracking events | String |
| legend_category | Name of category selected for legend-show and legend-hide events | String |