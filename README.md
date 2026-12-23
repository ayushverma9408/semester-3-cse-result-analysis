# Semester 3 CSE Result Analysis — NIT Silchar

A reproducible, cohort-wide analysis of the **updated** provisional B.Tech CSE Third Semester result for academic year 2026–2027.

## Updated source and coverage
- Official updated result generated **23 December 2026, 15:52**.
- 165 student entries across all 24 PDF pages; all 165 have SGPA and CGPA values in this revision.
- Serial 114 / roll `25CS10117` now has SGPA 6.93 and CGPA 7.55 (the earlier PDF showed these fields blank).
- Rankings use descending competition ranking; ties share a rank and later ranks are skipped.
- The source is provisional; a later institute revision may change the data.

## Headline statistics
- Mean SGPA: **7.7708**; median SGPA: **7.84**.
- Mean CGPA: **7.6718**; median CGPA: **7.79**.
- Highest SGPA: **9.94**; highest CGPA: **9.74**.
- 23/165 students have SGPA ≥ 9.00; 71/165 have SGPA ≥ 8.00.
- 14/165 students have SGPA below 6.00.

## Graphs
- [SGPA line graph](graphs/sgpa_line_graph.svg)
- [CGPA line graph](graphs/cgpa_line_graph.svg)
- [SGPA / CGPA distribution graph](graphs/sgpa_cgpa_distribution.svg)

## Repository contents
- `analysis/cohort_report.md` — complete cohort statistics, top/bottom lists, subject-wise grade counts, graphs, and methodology.
- `data/students.csv` — all 165 students with SGPA, CGPA, competition ranks, and source page.
- `data/subject_grade_counts.csv` — subject-wise grade frequencies.
- `data/sgpa_cgpa_graph_data.csv` — line-chart data points.
- `data/statistics_graph_data.csv`, `data/summary_statistics.json` — statistics data for charts.
- `data/sgpa_rankings.csv`, `data/cgpa_rankings.csv` — complete rankings.
- `data/overall_grade_frequency.csv` — overall grade frequency counts.

## Official source
[Updated NIT Silchar CSE Semester 3 provisional result (23 Dec 2026)](https://www.nits.ac.in/storage/files/updated-provisional-result-third-semester-btech-computer-science-engineering-2026-2027-2.pdf)
