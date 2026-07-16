Parse the Apache-style access log at `/app/access.log` and produce a JSON summary report at `/app/report.json`.

The report must contain exactly these keys:

1. `total_requests` — the total number of log lines (integer).
2. `unique_ips` — the number of distinct client IP addresses (integer).
3. `top_path` — the request path that appears most frequently (string).
