## Summary of Changes

I focused on identifying and fixing high-impact issues across both backend and frontend.

* Fixed incorrect SQL filtering logic by correcting AND/OR precedence in the repository query, which was causing inconsistent results when combining search and status filters.
* Removed an artificial delay (`Thread.sleep`) in the backend that was unnecessarily slowing down API responses.
* Added validation for invalid status values to prevent server crashes caused by improper input.
* Added pagination validation to ensure safe handling of page and pageSize parameters.
* Reduced excessive API calls from the frontend by implementing a debounce mechanism in the data fetching hook.
* Fixed loading and error state handling to ensure consistent UI behavior.
* Reset pagination when search or filter values change to improve user experience.

---

## What I Did Not Change

* I did not refactor the overall architecture or introduce database-level pagination due to the time constraint.
* I avoided adding new features and focused only on correctness, stability, and performance improvements.

---

## Biggest Risk

* The backend currently fetches all matching records into memory before applying pagination, which may not scale well with large datasets.
* The database queries are not optimized with indexes, which could impact performance as data grows.

---

## Tools Used

* Used ChatGPT for guidance in debugging and validating fixes.
* Used browser DevTools (Network tab) to analyze API requests and identify issues in real time.
