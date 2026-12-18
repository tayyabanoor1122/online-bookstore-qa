# Online Book Store: Manual QA Assignment

**Tester:** Tayyaba Noor
**Test run:** Release 1.0, Cycle 1 (17 December 2026)
**Application under test:** [Online Book Store demo, AI-generated](https://claude.ai/artifact/SofNBLCQEf55AtBHDY4BDR)

## Deliverables

| File | Contents |
|---|---|
| [Test plan](OnlineBookStore_TestPlan.docx) | High-level test plan |
| [Test cases](OnlineBookStore_TestCases.csv) | 31 test cases with classification and status |
| [Testworthy report](reports/Testworthy_Run_Report.pdf) | Run totals (the PDF lists the first 20 cases) |
| [Execution summary](reports/Test_Execution_Summary.docx) | All 31 cases, defects and exit criteria |
| [Run export](reports/testworthy_run_export.json) | Testworthy JSON export |
| [screenshots](screenshots) | Test suites and cases in Testworthy |

## Results

| Total | Passed | Failed | Blocked | Skipped |
|---|---|---|---|---|
| 31 | 26 | 3 | 1 | 1 |

## Open defects

| ID | Severity | Summary | Test case |
|---|---|---|---|
| BUG-001 | Medium | Invalid email is accepted during registration | TC-004 |
| BUG-002 | Medium | Lowercase author search returns no results | TC-013 |
| BUG-003 | High | Cart accepts a quantity above available stock | TC-022 |

**Conclusion:** exit criteria are not met while BUG-003 is open.

*The test cases CSV was compiled from the imported cases and the Testworthy run results, as no CSV export was found.*
