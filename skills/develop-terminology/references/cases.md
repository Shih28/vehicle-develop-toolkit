# Cases

Lessons from a project with a free-flying robot that is first judged in a simulator. Project details and numbers are left out because this repository is public.

| What happened | Lesson | Section |
| --- | --- | --- |
| The team wrote a fast simulator and proved that it predicts mission time and which version is faster. It had no walls. In the official simulator, the robot touched the floor. | A proof covers only the question it tested. "Which is faster" does not answer "is this path safe". | 2 |
| A control robot with no real physics picked almost as many winners as the fast simulator. Its time error was far larger. | Without the control, agreement on winners would have looked like strong proof. The time error was the useful evidence. | 2 |
| The official simulator flew one mass, while its controller settings gave another. | Official does not mean free of gaps. Check it too. | 2 |
| A profiler was built around the fast simulator, although its main purpose was flights in the official one. | Name the target and the purpose before building a tool. | 1, 2 |
| A manual asked for a "stable" vehicle and gave no number. A turning limit was proposed before anyone agreed what the word meant. It was not needed and would have cost points. | Agree on the reading first, then decide if a limit is needed. | 4 |
| A report showed "overshoot" without saying past what, or what the ideal was. | A metric needs a reference and an ideal. | 5 |
| Position data sometimes stopped for good, and slow computers made a version fail. Few normal runs showed either. | Cause such faults on purpose. | 6 |
