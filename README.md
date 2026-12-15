# ICE HOCKEY


## Project Overview

This GitHub repository focuses on visualizing and interpreting ice hockey data obtained from National Hockey League (NHL) and Professional Women's Hockey League (PWHL) games.

The data was collected using the `Rhockey` package and API function calls to obtain game and play-by-play information.

We will be focusing on variables such as empty-net situations (to determine when the goalie was not in the net), year, time, season, and game events. Our analysis will involve both NHL and PWHL data.

The project aims to explore patterns in goalie-pulling situations and investigate their relationship with game outcomes, particularly during overtime.

## Research Question

**Does pulling the goalie increase the probability of a win in overtime?**


## Project Objectives

- Explore and visualize empty-net situations across NHL and PWHL games.
- Examine how goalie-pulling patterns vary across different years and seasons.
- Investigate the timing of empty-net situations and the events associated with them.
- Explore the relationship between goalie pulling and overtime game outcomes.
- Compare goalie-pulling patterns between the NHL and PWHL.
- Interpret the findings using data visualizations and statistical analysis.

## Software Requirements

To run this project, you will need the following software:

- **R:** Version 4.6.1
- **RStudio:** Version 2026.11.1

Make sure both are installed on your machine before proceeding.

## Steps to Run the Code

1. **Clone the repository:** Clone this repository to your local machine using either GitHub Desktop or the terminal.

2. **Open the project:** Open the cloned project in RStudio.

3. **Navigate to the EDA folder:** Locate and open the folder titled `EDA` within the project directory.

4. **Run the code:** Browse the available R scripts and run the files you are interested in exploring.



- **R:** Data cleaning, analysis, and visualization.
- **RStudio:** Development environment for running R scripts.
- **ggplot2:** Creating static data visualizations.
- **tidyr:** Data Wrangling.
- **hms:** Dealing with time data.
- **readr:** Reading in the data. 
- **string:** Working with string data. 
- **scales:** Plotting. 
- **purrr:** Mapping functions for data wrangling.
- **jsonlite:** Pasring JSON objects.
- **Plotly:** Creating interactive visualizations.
- **dplyr:** Data manipulation and cleaning.
- **Rhockey package and API calls:** Obtaining NHL and PWHL hockey data.

The following visualizations provide examples of the outputs you should expect after installing the required packages and setting up the necessary tools to run the project.


![PWHL Positions](https://github.com/mac-ds212-f26/ds212-project-group-1/blob/main/figures/pwhl_positions.png?raw=true)


![Goal_Quality](https://github.com/mac-ds212-f26/ds212-project-group-1/blob/main/figures/goal_by_goal_quality.png.jpeg?raw=true)


![PWHL Teams](https://github.com/mac-ds212-f26/ds212-project-group-1/blob/main/figures/pwhl_teams.png?raw=true)


![NHL_deficits](https://github.com/mac-ds212-f26/ds212-project-group-1/blob/main/figures/nhl_deficit.png?raw=true)
