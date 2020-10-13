# Parameters
A set of variables that can be adjusted. 
> **Important**: In order to do its best work, Discover has to know the nature of the parameter in a Grasshopper model (each of these parameter types is represented by it's own component in Discover).
- **Continuous parameters** (slider in Grasshopper) - a value within a certain range, represented by a floating point or decimal number. Height / Width of the building may be a good example of using continuous parameters.
- **Categorical parameters** - a selection from a limited set of options, represented by an integer or whole number.
- **Sequence** - an ordering of a set of items, represented by a shuffled sequence of whole numbers. The process of taking a list of room programs and a list of spaces, and figuring out how to map the programs onto the spaces, we can represent with a Sequence parameter.

# Output types
Outputs are the metrics that we calculate from our parametric model. These outputs are supposed to tell the algorithm what we're looking for in our design. Without this algorithm will just produce random designs.

> Any number we generate as an output from our Grasshopper model we can assign to an either Objective or Constraint. Objectives are always trying to get the better result, whil Constraints are just trying to meet the requirements.

## Objectives
Functions representing the **goals** of the problem.
> The key to Objectives is that we don't know a concrete idea of what the resulting value should be - and that's the whole point of optimization.
- Minimize value
- Maximize value

> To drive an optimization problem we always need at least 1 objective.

## Constraints
Functions representing conditions that make a valid solution.
> Constraint gives us a hard condition that represents whether the design is successful or not. The number 1 goal of the algorithm will be to satisfy all the constraints.
- Must be **equal** to a certain value (hard constraint)
- Must be **smaller** than a certain value
- Must be **greater** than a certain value