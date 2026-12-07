HOW TO OPEN THIS PAPER IN OVERLEAF
1. overleaf.com -> New Project -> Upload Project -> choose this .zip file.
2. Overleaf opens main.tex and compiles it (pdfLaTeX, BibTeX run automatically).
   If you see "??" for references, click Recompile once more.

WHAT IS WHERE
main.tex                 title, abstract, sections 1-3 (intro, literature, method), back matter
sections/results.tex     section 4 (results)
sections/discussion.tex  sections 5-7 (discussion, limitations, conclusion)
references.bib           all references (each checked)
tables/                  tables + number macros, GENERATED from analysis/results/*.csv
figures/fig_*.tex        diagrams drawn in TikZ code (no AI images)
figures/fig_*.pdf        data plots drawn with matplotlib from analysis/results/*.csv
analysis/run_experiments.py   reruns every experiment (base-paper reproduction + both novelties)
analysis/make_tables.py       rebuilds tables/ and the data plots from the CSVs

TO REGENERATE EVERYTHING (on your laptop, in ml_project/paper/analysis):
  ..\..\.venv\Scripts\python.exe run_experiments.py
  ..\..\.venv\Scripts\python.exe make_tables.py      (needs matplotlib)
Do NOT edit numbers in tables/ by hand; edit the scripts and rerun them.
