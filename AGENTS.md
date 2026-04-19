# pySimpleDB — AGENTS.md

## Running the benchmark

```bash
python main.py --query Q1 --mode baseline   # No optimization, no indexes
python main.py --query Q1 --mode opt      # Join reordering + selection pushdown
python main.py --query Q1 --mode index     # B-tree indexes, original join order
python main.py --query Q1 --mode full      # Both optimization and indexes
python main.py --query all --mode baseline  # Run all queries
```

**Valid queries**: Q1, Q2, Q3, all
**Modes**: baseline, opt, index, full

## Database schema (auto-populated)

- `Student`: s_id, s_name, s_department, s_year (100 rows)
- `Instructor`: i_id, i_name, i_department (50 rows)
- `Course`: c_id, c_title, c_department, c_credits (20 rows)
- `Section`: sec_id, sec_course_id, sec_instructor_id, sec_semester, sec_year (300 rows)
- `Enrollment`: e_id, e_student_id, e_section_id, e_grade (500 rows)

## Key implementation files

- `solution.py` — BetterQueryPlanner, BTreeIndex, CompositeIndex, IndexScan, IndexQueryPlanner
- `benchmark.py` — Framework for running queries in different modes
- `Planner.py` — Base planners (TablePlan, SelectPlan, ProjectPlan, ProductPlan)
- `RelationalOp.py` — Predicate, Term, Expression, Constant

## Important schema facts

- `Schema.field_info = {field_name: {'field_type': str, 'field_byte_length': int}}`
- Field types are strings: `'int'` and `'str'` (not Python types)
- `Predicate.terms` — list of Term objects
- `Expression.exp_value` — Constant or field-name string
- `Constant.const_value` — raw Python value

## Query predicates (benchmark.py:206-210)

- Q1: `s_id = e_student_id AND e_section_id = sec_id AND sec_course_id = c_id AND c_department = 'CS'`
- Q2: `s_id = e_student_id AND e_grade = 'NC'`
- Q3: `i_id = sec_instructor_id AND sec_semester = 'Fall' AND sec_year = 2024`

## Critical constraint

**Modify ONLY `solution.py`** — the instructor may replace `benchmark.py` with hidden test queries using different schemas. Your solution must be general.

## Notes

- Database auto-recreates on each run (`benchmarkdb/` directory)
- Metrics: row count, execution time, block accesses