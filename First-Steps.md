Note: Test Driven Development!!

# Macrospin Test Case

The first step is to work towards a basic macrospin test case. The macrospin test case uses the Zeeman interaction with set gamma and alpha values. The simulation is run for time, t and the output is compared to an analytic solution.

In order to write the necessary code (and TESTS) to execute the macrospin test case, it is useful to define the order in which the simulation runs and calls functions. This helps in the define what code and tests require writing (and hopefully avoids writing unnecessary and/or over-complicated code).

The tests required here are not exhaustive. They are specified to give a guidance on the order to proceed with work.

| Pseudo Code            | Required Tests                     |
| -----------------------| -----------------------------------|
| Create Mesh            | Mesh Tests                         |
| Create Sim Object      | Test Sim setup                     |
| Set alpha              | Test setting of alpha              |
| Set gamma              | Test setting of gamma              |
| Add Zeeman interaction | Testing setting of Zeeman Field    |
|                        | Test computation of Zeeman Field   |
| set initial m          | Test correct setting of m          |
|                        | Test m is normalised correctly     |
| run simulation until t | Test sim runs until specified time |

Once the test have been written and the corresponding code to make the tests pass, can finally work on creating a test for the macrospin test case!