# Glossary

[S1] and similar are in [sources.md](sources.md). "Own wording" means no source was used.

## Agreed with the owner

| Term | Meaning | Applies to |
| --- | --- | --- |
| Stable | We are in control of the vehicle, and its movements are intended. It is not spinning out of control or shaking. It does not have to stand still, and a smooth turn is fine. | One free-flying robot project. Agree on it again in each new project |

## Often mixed up

| Terms | Difference |
| --- | --- |
| Verification / validation (of a product) | Meets its written requirements / does its job in its intended surroundings [S3] |
| Verification / validation (of a simulator) | Meets its own requirements and specifications / represents the real world accurately enough for the intended use [S1] |
| Fidelity / credibility | How much detail a simulator has (own wording) / how much its results can be trusted [S1]. High detail with no comparison is still not credible |
| Test stage / simulator quality | How much of the controller is real / how close the simulated world is to the target (own wording) |
| Rule limit / margin | What the rule forbids / the extra distance we keep from it (own wording) |
| Accuracy / repeatability | Close to the true value / close to each other when repeated (own wording) |
| True value / estimate | What the vehicle really does / what its sensors and software believe (own wording) |
| Anomaly / failure / fault | Unexpected performance / unacceptable performance / the cause that explains a failure [S11] |

## Simulators

| Term | Meaning |
| --- | --- |
| Plant | The thing being controlled, such as the vehicle with its motors [S4] |
| Referent | What simulation results are compared with: data, knowledge or theory [S1]. It can be the real system, a similar one, or a better simulator [S2] |
| Domain of validation | The range of conditions in which the simulator compared well with the referent [S2] |
| Extrapolation | Using a simulator outside that range [S2]. Always mark it |
| Reality gap | The difference between the simulated and the real system, mainly in motion and in sensing [S8] |
| Sensitivity analysis | Finding which inputs change the result most [S1] |
| Replay test | Sending recorded real commands to the simulator and comparing the motion [S8] |
| Sim-vs-real correlation | How well simulated scores predict real scores across several versions [S7] |

NASA scored the evidence behind a simulator from 0 to 4. For validation: 0 insufficient evidence, 1 the ideas agree with simple references, 2 agrees on small separate problems, 3 agrees with experiments on the problem of interest, 4 agrees with real-world data [S14]. This wording is from an early presentation. The current standard still rates validation, but its exact level texts were not read.

## Testing

| Term | Meaning |
| --- | --- |
| Closed loop | The controller's commands change the vehicle, and the vehicle's motion goes back to the controller (own wording) |
| Open loop | Commands are fixed in advance and don't react to the motion (own wording) |
| Back-to-back test | The same test cases on two forms of the controller, such as model and code, to show they match [S4] |
| Analysis, demonstration, inspection, test | The four ways to verify a requirement: calculate, show it working, look at it, measure it in detail [S3] |
| End-to-end test | Checks the whole system together, including its outside connections, in conditions as close to real use as possible [S3] |
| Test as you fly | Test the system the way it will be used, and use it the way it was tested [S13, S15] |
| Fault injection | Causing a fault on purpose to see the reaction (own wording; use of it: [S11]) |
| Operational design domain | The conditions a system was designed to work in. The term comes from automated driving [S9] |

## Motion metrics

These textbook terms assume a step from one resting value to another [S10]. For other motion, choose a reference first.

| Term | Meaning |
| --- | --- |
| Rise time | Time from 10 % to 90 % of the step |
| Settling time | Time until the error stays within 2 % of the step |
| Overshoot | How far the response goes past the final value, in percent of the step |
| Steady-state error | The error that remains after settling (own wording) |
