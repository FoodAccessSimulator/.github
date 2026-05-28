# Food Access Simulator (FEAST)

**FEAST** (Food Equity Access Simulation Technology) is an open-source platform for simulating and visualizing how changes to food retail locations affect household food access in a community. It combines agent-based modeling with interactive geospatial visualization, empowering nonprofits, local governments, researchers, and urban planners to make data-driven decisions about food equity.

**Website:** [foodaccesssimulator.org](https://foodaccesssimulator.org)
**Live demo:** [feast.pods.icicleai.tapis.io](https://feast.pods.icicleai.tapis.io)

## What It Does

FEAST models individual households and food stores as agents in a geospatial simulation. Users can:

- **Add or remove stores** to simulate new grocery locations or closures
- **Step through time** to observe how food access evolves across neighborhoods
- **Visualize access disparities** on an interactive map, with households color-coded by their food access score
- **Analyze statistics** including household income, vehicle access, and proximity to stores

The current base case covers **Franklin County, Ohio**, using Census Bureau household data and real store locations.

## Use Cases

- **Mobile market planning** - Evaluate where mobile food markets would have the greatest impact on underserved communities
- **Policy evaluation** - Assess the effects of food assistance policies on household access
- **Store closure impact** - Model the ripple effects when a grocery store closes in a neighborhood
- **Disaster response** - Simulate food access disruptions and plan emergency food distribution
- **Infrastructure programs** - Evaluate the potential impact of new food retail development

## Architecture

FEAST is split across two repositories:

| Repository | Stack | Description |
|---|---|---|
| [**FEAST-backend**](https://github.com/FoodAccessSimulator/FEAST-backend) | Python, FastAPI, Mesa, PostgreSQL/PostGIS | Agent-based simulation engine and REST API. Handles household and store agents, food access scoring (MFAI), geospatial queries, and simulation state management. |
| [**FEAST-frontend**](https://github.com/FoodAccessSimulator/FEAST-frontend) | React, Vite, Leaflet, Tailwind CSS | Interactive web interface with a three-panel layout: simulation controls, a Leaflet map with clustered markers, and a real-time data dashboard. |

### Data Sources

- **U.S. Census Bureau** - Household demographics (income, density, age, household composition)
- **Google Maps API** - Transportation network analysis and travel time calculations
- **OpenStreetMap** - Store locations and geographic features

## How It Works

1. **Initialization** - Household agents are created from Census data (income, household size, vehicles, workers). Store agents are placed at real-world locations sourced from OpenStreetMap.
2. **Simulation** - Each step represents a time period. The Mesa-based engine recalculates food access scores for every household based on proximity, travel mode availability, and store type.
3. **Scenario exploration** - Users modify the environment (add a supermarket, close a convenience store) and observe how access metrics shift across the population.
4. **Visualization** - Households appear on the map as green (high access), orange (moderate), or red (low access). Stores are shown as hexagons (supermarkets) or triangles (convenience stores).

## Getting Started

Each repository has its own setup instructions:

- **Backend**: Requires Python 3.11+, PostgreSQL with PostGIS. See [FEAST-backend README](https://github.com/FoodAccessSimulator/FEAST-backend#readme).
- **Frontend**: Requires Node.js. See [FEAST-frontend README](https://github.com/FoodAccessSimulator/FEAST-frontend#readme).

## Contributing

Contributions are welcome. Please open issues and pull requests in the relevant repository. See individual repo READMEs for development setup details.

For questions or feedback, contact **kaufmanlab@dpla.wisc.edu**.

## Funding

This project is developed at the **University of Wisconsin-Madison** with support from:

- **National Science Foundation** - [ICICLE AI Institute](https://icicle.ai/) (Award [OAC 2112606](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2112606))
- **Wisconsin Alumni Research Fund**
- **The Farm2Facts Gift Fund**

## License

See individual repositories for license details.
