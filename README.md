# Solar Cold-Chain Intelligence

### Renewable Energy Optimisation & Shared Cold Storage Management

**Developed by Far | Interactive Research & Development Prototype**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_Prototype-00897B?style=for-the-badge)](https://azadb2417.github.io/solar-cold-chain/)
![Status](https://img.shields.io/badge/Status-Working_Prototype-1E4965?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-Simulated-E5A832?style=for-the-badge)

---

## Overview

Solar Cold-Chain Intelligence is an interactive software prototype exploring how renewable energy forecasting, intelligent resource allocation and operational optimisation can improve the efficiency and accessibility of shared cold-storage facilities.

The project focuses on a practical challenge faced by small-scale farmers, fishing communities and food producers.

How can limited refrigerated storage capacity be allocated efficiently while making better use of available solar energy and reducing dependence on expensive grid electricity?

The prototype brings together two interconnected decision-making modules within a single responsive application.

**[Launch the Interactive Demonstration](https://azadb2417.github.io/solar-cold-chain/)**

No installation, registration or external software is required.

---

## The Challenge

Small-scale food producers often operate under several competing constraints.

- Limited access to affordable refrigerated storage
- Fluctuating renewable energy generation
- High electricity costs during peak periods
- Time-sensitive product admission requirements
- Competition for shared storage capacity
- Limited visibility of future energy availability

This project investigates how software-based decision support could help facility operators manage these constraints more effectively.

---

## Module 01 — Energy Planning & Optimisation

The energy planning module simulates the operation of a solar-powered cold-storage facility over a twelve-hour shift.

### Core capabilities

- Solar generation forecasting using linear regression
- Multiple weather scenarios
- Hourly energy demand modelling
- Solar, battery and grid energy allocation
- Intelligent ice-production scheduling
- Electricity tariff calculations
- Comparative operating cost analysis
- Interactive energy visualisation
- Hourly CSV data export

### Optimisation approach

The scheduling algorithm evaluates 66 possible combinations of two hourly ice-production cycles.

Each combination is assessed against forecast solar generation, refrigeration demand, battery availability and electricity tariffs.

The preferred schedule is selected according to three objectives, in order of priority.

1. Minimise total grid electricity expenditure.
2. Minimise grid energy consumption.
3. Select the earliest suitable operating schedule where results are equivalent.

Core refrigeration remains active throughout the simulated shift.

---

## Module 02 — Shared Storage & Resource Allocation

The storage management module explores how refrigerated capacity can be distributed among competing customers with different admission deadlines.

### Core capabilities

- Shared cold-storage capacity management
- Multiple customer requests
- Deadline-based admission prioritisation
- First-come, first-served allocation
- Comparative allocation analysis
- Split admission across available time slots
- Produce storage reservations
- Capacity validation and overbooking prevention
- Reservation reversal
- Automatic energy demand recalculation

### Allocation strategies

The prototype allows operators to compare two scheduling policies.

| Strategy | Decision logic |
|---|---|
| Earliest Deadline First | Prioritises requests with the most immediate admission deadlines |
| First Come, First Served | Processes requests in their original submission order |

Requests that cannot be accommodated within their admission deadlines are flagged for alternative storage arrangements.

---

## Integrated Decision Support

The two modules share a common operational model.

Changes to storage occupancy and customer reservations automatically affect estimated refrigeration demand, electricity consumption and operating costs.

This allows users to investigate the relationship between commercial decisions and energy performance within the same simulation.

---

## Example Simulation Results

The following results are generated using the default demonstration scenario.

| Performance indicator | Simulated result |
|---|---:|
| Forecast solar generation | 44.5 kWh |
| Grid electricity consumption | 25.5 kWh |
| Fixed schedule electricity cost | $7.95 |
| Optimised electricity cost | $6.08 |
| Estimated electricity savings | $1.87 |
| Grid cost reduction | 23.5% |
| Customer demand | 54 crates |
| First-come allocation | 48 crates |
| Deadline-based allocation | 50 crates |

These figures illustrate the behaviour of the computational model under specified assumptions. Actual commercial performance would require site-specific data and independent validation.

---

## Technical Implementation

| Component | Technology / Method |
|---|---|
| User interface | HTML5 and CSS3 |
| Application logic | JavaScript |
| Data visualisation | SVG |
| Solar forecasting | Linear regression |
| Scheduling | Exhaustive constrained optimisation |
| Resource allocation | Deadline-based scheduling |
| Energy management | Rule-based energy dispatch |
| Data export | CSV |
| Deployment | GitHub Pages |

The prototype is implemented as a self-contained browser application with no external runtime dependencies.

---

## Simulation Parameters

| Parameter | Configuration |
|---|---:|
| Solar array capacity | 12 kWp |
| Battery capacity | 10 kWh |
| Minimum battery reserve | 2 kWh |
| Maximum hourly battery transfer | 3 kWh |
| Simulation period | 06:00–18:00 |
| Ice-production cycles | 2 |
| Energy per ice-production cycle | 4 kWh |
| Standard electricity tariff | $0.18/kWh |
| Peak electricity tariff | $0.38/kWh |
| Synthetic training data | 60 days |
| Synthetic evaluation data | 10 days |

All parameters are illustrative and intended for research and demonstration purposes.

---

## Try the Demonstration

### Scenario 1 — Changing Weather Conditions

1. Open the Energy Plan module.
2. Select Clear skies.
3. Change the forecast to Afternoon cloud.
4. Select Overcast.
5. Observe how the recommended operating schedule and electricity costs change.

### Scenario 2 — Intelligent Storage Allocation

1. Open the Storage Queue module.
2. Set available capacity to 32 crates.
3. Select First come, first served.
4. Switch to Earliest deadline first.
5. Compare the number of successfully admitted crates.

### Scenario 3 — Integrated Energy Management

1. Reserve eight additional crates in the Greens storage bay.
2. Return to the Energy Plan module.
3. Review the updated electricity demand and operating costs.
4. Expand the hourly dispatch table.
5. Export the calculated results as a CSV file.

Use the Reset button to restore the original simulation.

---

## Testing & Validation

The prototype has undergone computational and functional testing, including:

- 612 combinations of capacity, weather, allocation policy and produce occupancy
- Battery capacity and reserve constraints
- Energy balance verification
- Scheduling cost comparison against the fixed baseline
- Storage capacity validation
- Reservation and cancellation functionality
- CSV export verification
- Responsive layout checks across five viewport widths

Testing was conducted using simulated operating conditions.

---

## Future Development

The proposed production architecture would extend the current prototype through the following capabilities.

- Python and FastAPI backend services
- PostgreSQL relational database
- React-based customer and administrator interfaces
- Live weather forecasting integration
- Site-specific machine learning models
- Product-specific thermal requirements
- Intelligent spoilage-risk assessment
- Multi-facility management
- IoT sensor and equipment integration
- Real-time monitoring and alerts
- Carbon emissions and sustainability reporting

---

## Project Scope & Limitations

This application is a functional proof of concept designed to demonstrate computational logic, operational decision-making and user experience.

It currently uses synthetic datasets and illustrative engineering assumptions.

The prototype does not control physical refrigeration equipment, provide certified food safety assessments or guarantee real-world energy savings.

Physical deployment would require site-specific engineering validation, equipment specifications and appropriate safety controls.

---

## Running Locally

Download or clone this repository and open `index.html` in a modern web browser.

No package installation, database configuration or local server is required.

---

## Author

**Far**

Software Development | Algorithmic Optimisation | Decision Support Systems

---

*Exploring practical applications of intelligent software to improve resource efficiency, renewable energy utilisation and food preservation.*
