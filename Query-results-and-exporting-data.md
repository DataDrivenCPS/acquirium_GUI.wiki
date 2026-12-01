When queries are run using the 'Run' button in the 'Query builder window', the metadata results are shown in the 'Query results window.'

<img width="684" height="292" alt="The tanks in the watertap seawater-ro model and their measurements." src="https://github.com/user-attachments/assets/ac153e08-d5c1-4cea-8105-1d413468f410" />

If measurements are not included in the query steps, only the metadata of the query results is accessible.

## Viewing readings

With measurements included in the query steps, click the 'View readings' button to view the time-series measurements for the query metadata.
* Click the 'Back to metadata' button to view/export the result metadata.

| 🗒️ Note |
| :--- |
| If a row in the metadata does not have time-series measurements associated with it, even if it is a measurement row, it will not populate in the readings view. |

<img width="1149" height="348" alt="The query readings window displaying the tanks in the watertap seawater-ro model with available rows of measurements, limited to one row for readability." src="https://github.com/user-attachments/assets/d1b21337-d0d7-412c-a46d-bd024640bf0b" />

The readings table is time-dependent and is organized by divider lines into the entities that have measurements. Each column maintains a measurement, but the dividing lines in the table represent separation between entities in case different entities have the same measurement.
* Units are displayed inside brackets alongside the measurement title.
### Data options

Multiple options exist to view the readings table in different formats.

* **Readings per stream** - The amount of readings per measurement that are shown.
* **Order** - Whether the newest or oldest readings should be shown first, regardless of how many readings are set per stream.
* **Layout** - The default wide layout maintains a column per measurement, while the narrow layout permits data aggregation and maintains a row per time interval and measurement.

### Data aggregation

The readings table must be viewed in a narrow format for data aggregation to occur. Users can either group by the readable stream name or stream identifier in the 'Group by' box under Data Aggregation to aggregate data.

| 🗒️ Note |
| :--- |
| In order to return back to the wide table format, a user must select the 'No grouping' option in the 'Group by' dropdown. |

<img width="1160" height="355" alt="image" src="https://github.com/user-attachments/assets/d36d9138-9ccd-448e-a421-9acf970054ff" />

Users have the option to select summary statistics from the dropdown to aggregate data. By default, count is selected, but the following statistics are available:

| Statistic   | Description |
| -------- | :------ |
| count  | The number of readings per measurement. |
| mean | The average of the measurement readings. |
| min | The minimum of the measurement readings. |
| max | The maximum of the measurement readings. |
| sum | The sum of the measurement readings. |
| first | The oldest reading of the measurement. |
| last | The newest reading of the measurement. |

## Exporting data

Users can export metadata and readings results to CSV, JSON, or TXT formats by clicking their respective buttons at the top of the 'Query results' window.

Users can choose to name the exported file, although the default naming convention is as follows:
* _Metadata_: `query-metadata-[YYYY]-[MM]-[DD]`
* _Readings_: `query-readings-[YYYY]-[MM]-[DD]`

