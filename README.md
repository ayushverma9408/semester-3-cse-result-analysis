# Semester 3 CSE Result Analysis — NIT Silchar

A reproducible, cohort-wide analysis of the official provisional B.Tech CSE Third Semester result for academic year 2026–2027.

## Coverage
- 165 student entries across all 24 pages of the source PDF.
- 164 students have published SGPA and CGPA values; one entry has both fields blank and is excluded from ranking/statistics.
- All listed student-subject grades are included in the source-derived subject frequency data.
- Competition ranking is used: ties share a rank and subsequent ranks are skipped.

## Headline findings
- Mean SGPA: **7.683**; median SGPA: **7.76**.
- Mean CGPA: **7.619**; median CGPA: **7.76**.
- Highest SGPA: **9.96**; highest CGPA: **9.74**.
- 24/164 students have SGPA ≥ 9.00; 69/164 have SGPA ≥ 8.00.
- 16/164 students have SGPA below 6.00.

## Repository contents
- `analysis/cohort_report.md` — full cohort summary, top/bottom lists, grade distributions, methodology, and data caveats.
- `data/students.csv` — all 165 entries with SGPA, CGPA, and competition ranks where published.
- `data/subject_grades.csv` — each student's subject-grade pairs, retaining course-code variations and extra/backlog courses.
- `data/subject_grade_counts.csv` — subject-wise grade counts.

## Source
NIT Silchar, *Provisional UG Third Semester Result, 2026–2027*, CSE department, generated 22 December 2026.  
[Official PDF](https://www.nits.ac.in/storage/files/provisional-result-third-semester-btech-computer-science-engineering.pdf)

## Important caveat
The PDF is explicitly **provisional**. Serial 114 (25CS10117) has blank SGPA/CGPA fields, and one grade cell is printed as `--`; these have not been guessed or imputed. Some students also have additional/backlog subjects and elective course-code variants. See the report for details.
