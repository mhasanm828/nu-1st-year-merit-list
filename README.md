# NU 1st Year Merit List

জাতীয় বিশ্ববিদ্যালয় অনার্স ১ম বর্ষ পরীক্ষা ২০২৫ — সকল কলেজের মেধা তালিকা।

Live site: https://mhasanm828.github.io/nu-1st-year-merit-list/

## What it is

One page, same design as the BM College merit-list page: pick a college, pick a
department, see the merit list with GPA, paper-wise grades and result.
Filter tabs: সবাই / Promoted / Fail আছে / Regular / Improvement.

## Data

- 13 colleges, 48 departments, 9,282 students (Honours 1st Year, Exam 2025).
- All data comes from the National University official result site
  (result.nu.ac.bd) via the NU API — no invented data.
- GPA rule: credit-weighted, Fail = 0.00, Absent excluded. Merit rank only
  for Regular/Irregular students who pass every paper. Fail/Absent shows as
  a count (e.g. `2F`, `1Ab`) instead of a GPA.

## Files

- `index.html` — the merit-list page (college + department selectors).
- `data.json` — all colleges/departments/students in the page's format.
- `convert.py` — rebuilds `data.json` from the raw NU API JSONs and the
  BM College merit-list data. To add a future merit list, add one entry to
  `DEPTS` in `convert.py` and run `python3 convert.py`, then re-push.

## Update

```bash
cd ~/workspace/nu-1st-year-merit-list
python3 convert.py
python3 push.py
```
