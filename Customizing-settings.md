Occasionally, we would like to modify the query result output based on the data required, or make Acquirium's text matching algorithm more strict or forgiving. The Settings Bar on the GUI's header bar allows you to do so!

### Text resolution settings

* **Minimum Candidate Score** - sets the minimum resolution score a candidate must meet to not trigger the candidate pick list. If the text matching algorithm finds a candidate that meets or exceeds the score, you don't have to choose candidates on your end. (Default 0.4, Range 0-1)

* **Candidate Tie Margin** - if multiple candidate scores are within this margin, the candidate pick list is triggered. Lowering this margin will likely reduce resolving candidates client-side, while widening the margin will result in more instances where the user must pick a candidate. (Default 0.1, Range 0-1)

* **Candidates Shown** - the maximum amount of top candidates the candidate pick list shows. If more candidates exist for free text matching than what is shown, only the top __n__ candidates by score are shown, where __n__ is the set number. (Default 5, range 2-20)

| 🗒️ Note |
| :--- |
| Since the tie margin and minimum score settings work in conjunction, you may still have to choose between candidates if one setting triggers the candidate list while the other setting is met. |

### Query results settings

* **Maximum Rows** - the maximum amount of rows for every query result. This does _not_ boost query performance, as rows are truncated after results are retrieved. (Default 1000, range 1-100,000)

<img width="354" height="661" alt="image" src="https://github.com/user-attachments/assets/9788f2c1-a7e4-4a88-8232-0bd2c7437991" />
