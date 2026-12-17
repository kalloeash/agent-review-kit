# Brief: dynamic tests

Done by the lead, or by one agent with shell access to the disposable instance only.

1. Build and start the subject from the reviewed commit with made-up data. Record how in `dynamic-tests.md`.
2. Write one test case per claim to be tested. Number them `T-01`, `T-02`. Each has: what it tests, the finding it
   belongs to, the script in `tests/`, the expected result if the system is sound, the result seen.
3. Always include:
   - a sweep of every route without sign-in;
   - session tests: reuse after sign-out, a token of one user on another's object, cookie flags;
   - an authorisation matrix: every role against every kind of object of another user, tenant or entity, read and
     write;
   - injection and malformed input on every route, from the API description when one exists;
   - the top findings of the passes, each reproduced or shown not to reproduce;
   - database checks as the runtime role.
4. Add when the subject has them: sockets and realtime, file upload, background jobs, a load test at the stated
   number of users.
5. Scripts that try to crash or flood carry that in their name and in their first line.
6. After the tests: raise, lower or drop findings on the result, and say so in the finding.

Rules 24 to 27 of `rules/review.md` apply without exception.
