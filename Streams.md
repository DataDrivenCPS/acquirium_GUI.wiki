## What are streams?

A stream is a series of time-stamped values. Streams are registered with the Acquirium client, and their metadata can be viewed in the GUI's stream window or by querying the stream.

## The streams window

<img width="723" height="478" alt="A screenshot of the streams window with the WaterTAP seawater-ro model. The cartridge-filtration-out-toc-concentration stream is selected. The label, latest value, and unit columns are displayed." src="https://github.com/user-attachments/assets/de0c956d-6d75-49e8-af5e-adb8b37f910a" />


The below table explains each column of the streams window's table:

| Column | Purpose | 
|:------:|:---:|
| Label | The name of the stream. |
| Latest value | The latest measurement value observed from the stream. |
| Unit | The unit of the stream's measurement. |
| Latest reading (Local time) | The time when the latest value from the stream was produced. |
| Quantity kind | The quantity kind of the stream. |
| Source | The source of the stream, if available. |
| Property | The namespace-qualified label of the stream. |

## Query streams

Streams can be queried by clicking on the stream's row that you want to view measurement results for.
Multiple streams can be queried using Ctrl-Click (Or Cmd-Click on Mac).
Streams can also be deselected by using Ctrl-Click.

To move through the Streams window without using a mouse, use Tab to move down through stream rows, and use Enter to select a stream.
Ctrl-Enter will select multiple streams.

## Viewing stream measurements

The stream metadata will automatically populate in the Query results window. Click 'View readings' to view the time-series measurements for a stream.
Using and running queries built from the Query builder window take precedence over any streams selected for metadata/measurement readings.

Read more on streams [here.](https://github.com/DataDrivenCPS/acquirium/blob/main/docs/reference/client/streams.md)