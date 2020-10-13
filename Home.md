# Welcome to the Discover wiki
Discover is a Rhino+Grasshopper-based workflow for generative design for AEC space. It involves the integration of a rule-based geometric system, a series of measurable goals, and a system for automatically generating, evaluating, and evolving a large number of design options. The result is a tool to explore a wide design space, and get closer and closer to achieving all of the goals simultaneously.

> Important! This repo contains only the server part of Discover application. In order to use Discover in Grasshopper, you'll also need to install the plugin - [download Discover from Food4Rhino](https://www.food4rhino.com/app/discover).

The following components are included in the Discover plugin for Grasshopper:
- Connect: connects the Grasshopper model to the Discover server.
- Continuous: gets a set of continuous (decimal number) input parameters from the Discover server.
- Categorical: gets a set of categorical (whole number) input parameters from the Discover server.
- Sequence: gets a shuffled list of ordinal values from the server.
- Objective: sends a numerical value as an objective to the Discover server.
- Constraint: sends a numerical value as a constraint to the Discover server.
- Screenshot: captures a screenshot of each design.

### Installing Grasshopper components:
In Grasshopper, choose `File > Special Folders > Components` folder. Make sure you delete all earlier versions of `Discover.gha` if there are any. Save the `gha` file to that directory.
Right-click the `File > Properties >` make sure there is no "blocked" text
Restart Rhino and Grasshopper
