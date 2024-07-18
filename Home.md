# Downscaling Project

## Overview
Welcome to the Downscaling Project! This project focuses on optimizing the selection of Census Planning Areas (CPAs) based on the Levelized Cost of Energy (LCOE) to meet specific energy requirements. The goal is to downscale CPAs for each cluster and select those with the lowest LCOE to produce the required megawatts (MW) of energy.

## Contents
- [Introduction](#introduction)
- [Data Sources](#data-sources)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Functions and Modules](#functions-and-modules)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)

## Introduction
The Downscaling Project is designed to:
- Load and preprocess capacity and LCOE data.
- Optimize CPAs based on the lowest LCOE.
- Merge CPA data with geographical information.
- Save the selected CPAs and create visualizations.

## Data Sources
- **Capacity Data**: Contains information about the capacity of different energy resources in various zones.
- **LCOE Data**: Contains the Levelized Cost of Energy for solar PV and onshore wind resources.
- **Geographical Data**: Contains geographical information for CPAs, including geometries.

## Project Structure
downscaling_project/
│
├── data/
│ ├── combined_capacity_MGA_max.csv
│ ├── solar_lcoe_ipm_metro_county.csv
│ ├── onshorewind_lcoe_ipm_metro_county.csv
│ ├── NY_solar_layer-new.csv
│ └── Generators_data.csv
│
├── src/
│ └── down_scaling_final.py
│
├── outputs/
│ └── selected_cpas_utilitypv.csv
│
└── README.md