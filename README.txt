Project Title: BioBalance: Visualizing Recovery and Performance Dynamics

Author: Thomas Nguyen
Course: DSC 4320 – Data Visualization
Date: 3/30/26

--------------------------------------------------

Design Rationale:

The primary goal of this project was to clearly visualize how sleep, strain, and sleep debt relate to recovery. A scatter plot was chosen because it is the most effective way to show relationships between two continuous variables. Recovery score was placed on the y-axis, while each lifestyle factor (sleep, strain, and sleep debt) was placed on the x-axis to allow direct comparison.

Color was used as an additional visual encoding for recovery score in the sleep visualization through a gradient (Viridis color scale). This helps emphasize patterns and makes it easier to identify trends at a glance.

An interactive dropdown menu was implemented instead of displaying multiple plots at once. This decision was made to reduce clutter and allow users to focus on one relationship at a time while still enabling easy comparison between variables.

Alternative approaches considered included:
- Using multiple static plots (rejected due to lack of interactivity)
- Faceting all variables in one view (rejected because it reduced clarity and space)
- Using line charts (rejected because the data is not time-series focused in this context)

The final design prioritizes clarity, simplicity, and user interaction.

--------------------------------------------------

Development Process:

The development process involved several stages, including data preparation, visualization design, and refinement.

Approximately 6–8 hours were spent on this project. The most time-consuming aspects were:
- Debugging Plotly code and ensuring traces updated correctly with the dropdown
- Structuring the Quarto document and resolving rendering issues
- Formatting and cleaning the dataset (handling missing values and variable types)

Additional time was spent improving usability, including adding hover tooltips, adjusting color schemes, and refining layout and styling (such as implementing a navy blue theme).

A key challenge was ensuring that each dropdown selection correctly updated both the data and axis labels. This required careful structuring of Plotly traces and update menus.

Overall, the process involved iterative improvements, testing different visualization approaches, and refining the final dashboard to balance functionality and visual clarity.

--------------------------------------------------
