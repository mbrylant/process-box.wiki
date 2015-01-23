Process Box has been conceived to allow for **efficient unit testing of jBPM
BPMN process models** right from the IDE with **jUnit**

The intent was to circumvent long polls and allow for the early quality feedback
look, therefore aiming to eliminate fundamental errors creeping up into
downstream phases of the BPMN process implementation.

The fundamental approach taken is based on the jBPM engine's core capability to
configure activity handlers dynamically thus decoupling process flow from
activity logic.

From the unit test perspective, the following aspects of the jBPM process
execution are essential, and if subjected to early quality assurance, will
reduce effort and grief involved in downstream resolution of problems:

-   **conditional node activation** for verification of a correct flow execution

-   **process variable state changes** for verification of process
    initialization, mapping of return values

-   **node activation inputs and outputs** for verification of expected
    invocation of activities and their expected returns back into the process
    knowledge session
