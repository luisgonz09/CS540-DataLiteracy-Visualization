# CS 540 Data Literacy and Visualization Portfolio

Luis D. Gonzalez Sanchez · Southern New Hampshire University

I develop applications for a solar company. This portfolio shows how I use data to investigate a question, check whether the evidence supports an answer, and communicate what different audiences can do with the results.

## Projects

### 1. State solar generation and market opportunity

[Executed notebook](Projects/Solar/LuisGonzalezCS540FinalProject.ipynb) · [Stakeholder narrative](Projects/Solar/LuisGonzalezCS540DataDrivenNarrative.docx)

- **What I did:** Combined 2024 electricity generation and population data for the 50 states and Washington, D.C., then compared utility-scale solar output, output per resident, and share of local generation.
- **What I learned:** The largest producers are not necessarily the most solar-intensive markets. A change in the denominator can change which places stand out.
- **Why it matters:** Business teams can narrow the list of states to research, while energy planners can identify peers. The charts do not measure household adoption or justify an investment on their own.

### 2. Washington transit ridership

[Executed notebook](Projects/Transit/LuisGonzalezCS540ModuleSevenActivity.ipynb) · [Findings report](Projects/Transit/LuisGonzalezCS540ModuleSevenReport.docx)

- **What I did:** Compared King County, Spokane Transit Authority, and the City of Longview using total trips, trips per service-area resident, and service characteristics.
- **What I learned:** A per-resident comparison gives smaller providers more context, but boardings per resident are not a count of unique riders.
- **Why it matters:** A transit nonprofit can use the comparisons to decide where to investigate access, service availability, or operating costs before recommending changes.

### 3. Exploratory and explanatory analysis in software development

[Written report](Projects/AnalysisMethods/LuisGonzalezCS540ModuleSevenAssignment.docx)

- **What I did:** Compared how exploratory and explanatory analysis fit into a software-development workflow and described visualizations suited to each purpose.
- **What I learned:** A chart that helps a team discover patterns does not necessarily communicate a finding clearly to stakeholders.
- **Why it matters:** Software teams can use exploration to decide what to investigate and a focused narrative to explain what action the evidence supports.

## Running the notebooks

The notebooks include saved output and can be reviewed without running Python. To rerun, install the packages in `requirements.txt`, start Jupyter, and run each notebook from its own project folder so it can find the included inputs.

The solar project uses the [EIA historical state electricity tables](https://www.eia.gov/electricity/data/state/) and the [U.S. Census Bureau's Vintage 2024 population estimates](https://www.census.gov/programs-surveys/popest/data/data-sets.2024.html). The transit project uses the February 2025 Complete Monthly Ridership file supplied for the course.
