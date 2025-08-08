# DuckDuckGo Manual Test Cases

---

## Test Case 1: Search for a keyword using DuckDuckGo

- **Test ID**: DDG001  
- **Module**: Search  
- **Title**: Search returns results for valid keyword  
- **Preconditions**:
  - User has internet access
  - User is on the DuckDuckGo homepage: https://duckduckgo.com/

- **Test Steps**:
  1. Click on the search input field
  2. Type in the keyword: `python selenium`
  3. Press the Enter key

- **Expected Result**:
  - A list of search results appears
  - The results are relevant to the entered keyword
  - The page title updates to include the keyword

- **Test Type**: Functional test  
- **Priority**: Medium  
- **Severity if fails**: High
