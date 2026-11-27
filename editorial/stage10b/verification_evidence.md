# Python Verification Evidence

**Date:** 2026-11-27  
**Runtime:** Python 3.13.18  
**Scope:** examples in the `TP-000006` calibration article. No application source is executed or modified.

## Command

The following command was run from PowerShell with stdin passed to Python:

```powershell
@'
def find_max(nums):
    if not nums:
        raise ValueError("find_max requires a non-empty list")
    best = nums[0]
    for i in range(1, len(nums)):
        if nums[i] > best:
            best = nums[i]
    return best

def first_occurrence(nums, target):
    i = 0
    while i < len(nums) and nums[i] != target:
        i += 1
    return i if i < len(nums) else -1

print("find_max:")
for nums in ([3, 1, 4, 1, 5], [-5, -2, -9], [7], [2, 2, 2]):
    print(f"  find_max({nums}) = {find_max(nums)}")
try:
    find_max([])
except ValueError as error:
    print(f"  find_max([]) -> ValueError: {error}")

print("first_occurrence:")
cases = [
    ("empty list", [], 5, -1),
    ("first-position match", [7, 7, 9], 7, 0),
    ("duplicate match", [4, 7, 7, 9], 7, 1),
    ("missing target", [4, 7, 7, 9], 5, -1),
    ("last-position match", [4, 9, 8, 7], 7, 3),
]
for name, nums, target, expected in cases:
    actual = first_occurrence(nums, target)
    status = "PASS" if actual == expected else "FAIL"
    print(f"  {status} | {name} | first_occurrence({nums}, {target}) = {actual} | expected {expected}")
'@ | python -
```

## Actual output

```text
find_max:
  find_max([3, 1, 4, 1, 5]) = 5
  find_max([-5, -2, -9]) = -2
  find_max([7]) = 7
  find_max([2, 2, 2]) = 2
  find_max([]) -> ValueError: find_max requires a non-empty list
first_occurrence:
  PASS | empty list | first_occurrence([], 5) = -1 | expected -1
  PASS | first-position match | first_occurrence([7, 7, 9], 7) = 0 | expected 0
  PASS | duplicate match | first_occurrence([4, 7, 7, 9], 7) = 1 | expected 1
  PASS | missing target | first_occurrence([4, 7, 7, 9], 5) = -1 | expected -1
  PASS | last-position match | first_occurrence([4, 9, 8, 7], 7) = 3 | expected 3
```

## Interpretation

- `find_max` works for positive, all-negative, singleton, and all-equal non-empty inputs.
- `find_max` rejects the empty list explicitly; the article's proof assumes `n >= 1`.
- `first_occurrence` distinguishes empty, first position, duplicate, missing, and last-position cases.
- The duplicate case returns the first occurrence (`1`), not the second (`2`).
- The last-position case uses `[4, 9, 8, 7]` so that the first and only occurrence is at index `3`; `[4, 7, 9, 7]` would correctly return `1`, not `3`.

These results support the examples but do not replace the invariant proof. The proof is the general argument; the tests are boundary evidence.
