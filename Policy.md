Policy is a ROS2 package intended to govern the behavior of the robot in the environment.
It learns how to orchestrate a set of low-level behaviors according to a reward metrics.

For this specific experiment, the resulting task is expected to be *foraging*, potentially with task partitioning.
We envision that the robot will need the following low-level behaviors to achieve this goal:
- explorer: maps the area and identifies objects in it;
- forager: pushes objects towards the nest;
- spooler: navigates between the nest and the exchange area to, more efficiently, bring the preys to the nest.

The orchestration of the behaviors requires several transition scenarios:
- prey: enables the transition when a prey is identified;
- ground: enables the transition when a specific ground color is identified.
