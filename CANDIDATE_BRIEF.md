# TeamDesk practical assessment

You have 45 minutes, excluding environment setup. Focus on Login and Users. Other pages are optional exploration. Test the app; do not fix its source.

1. Write 6–8 prioritized test cases with steps and expected results.
2. Manually execute at least four cases and record actual results and status.
3. Report any observed defects with clear reproduction steps, expected versus actual behavior, and evidence. No predetermined number is required.
4. Automate these scenarios, preferably with Playwright + TypeScript:
   - A: Successfully log in, search for `peter`, select Active, and assert exactly Peter Parker and Peter Quill (and no other records).
   - B: Search for a nonexistent user, assert the empty state, clear filters, and assert page 1 with the original first five users: Peter Parker, Stephen Strange, Wanda Maximoff, Tony Stark, Peter Quill.
5. Submit test cases, manual results, defect reports, automation code, execution results, and a short limitations note. Blank templates are in submission/. Place automation in candidate-tests/ and include instructions for executing it.

Valid tests may fail because application defects exist. Do not change expected results just to get green tests. Read README.md for expected behavior.

AI tools and documentation are allowed. You must understand, execute, and verify all submitted code and be able to explain your choices. Use another automation framework only if the interviewer agrees. No elaborate framework or presentation is required.
