# Reading a QShield report

[Back to QShield](README.md) &middot; [Raw JSON](examples/report.json)

The sample covers a partial 15-minute window for the synthetic rule `admin`. Its source is `fixture` and the simulated flag is true.

1. **Read the scope first.** This is a historical example. It cannot establish the state of a live request.
2. **Read each connection separately.** The client-edge row has 970 hybrid, 20 classical and 10 unknown observations. A rule requiring hybrid exchange on that connection would flag 20 + 10 = 30 observations.
3. **Check the origin.** The edge-origin row has 1,000 unknown observations. Unknown means the group could not be established. It does not establish that a classical group was used.
4. **Avoid double counting.** Adding 30 and 1,000 would treat observations on separate connections as distinct requests. The report contains no request-level binding.

For the next measurement, identify where each TLS connection ends and whether that provider offers current, request-specific metadata. Keep missing evidence unknown.
