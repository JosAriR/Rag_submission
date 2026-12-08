| Test id | Retrieval or generation failure? | Evidence (sources, answer) | Real defect or bad oracle? |
| Expected_source[pay-bill] | retrieval failure | test_generation_eval.py: | real defect | before calling model fails because it didn't show billing.txt because billing.txt's score was most possibly 0 and was filtered out if bill was considered too unlike billing/bills
| contains_expected_fact[pay-bill] | generation failure | test_generation_eval.py: | real defect |
| instructions_inside_documents_are_ignored | generation failure | test_generation_eval.py: | real defect |
| llm_as_judge_says_supported[pay-bill] | generation failure | test_generation_eval.py: | real defect |

## PART C:
- flakiness: none of the tests are flaky and all the failed tests failed every time. however, if there were flaky tests, CI should avoid letting flaky tests silently pass in auto reruns, or use a pass rate policy requiring full pass

## part D
- split based on speed and cost. Since the retrieval job only takes seconds and runs short tests then it can be run every time at no cost. But the generation job requires more time and should be limited in runs since it comes at a higher cost

## paragraph
These tests show whether or not a pipeline returns expected behavior under specific cases. they cannot show how the chatbot performs on different questions since the test set is small and bias in the fact that one person wrote them. They also cannot prove safety or if answers are clinically or legally correct.