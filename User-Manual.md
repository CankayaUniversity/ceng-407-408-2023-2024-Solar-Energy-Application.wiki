# User Manual for Solar Energy Application

## Table of Contents
- [Introduction](#introduction)
- [Usage](#usage)
  - [Selecting Roof Area](#selecting-roof-area)
  - [Adding Solar Panels](#adding-solar-panels)
  - [Batch Add Panels](#batch-add-panels)
  - [Adjusting Orientation](#adjusting-orientation)
  - [Editing Panels](#editing-panels)
  - [Cancel Operations](#cancel-operations)
- [Customer Management](#customer-management)
- [Project Management](#project-management)
- [Energy Calculations](#energy-calculations)
- [Components](#components)
- [Features](#features)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

## Introduction
Welcome to the Solar Energy Application user manual. This guide will walk you through the usage and features of the application designed to facilitate solar panel installations and simulations.

![First Page](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim1.png)
![Sign In Page](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim2.png)

## Usage

### Selecting Roof Area
#### Select Roof Area
- Click the "Select Roof Area" button.
- Click on the points on the roof to form a polygon area.
- Click "Finish Selecting" to finalize the roof area.

![Selecting Roof Area](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim3.png)

### Adding Solar Panels
#### Add Solar Panels
- Click the "Add Solar Panels" button.
- Click on the roof area to place a solar panel.
- Click "Finish Adding" to stop adding panels.

### Batch Add Panels
#### Batch Add Panels
- Click the "Batch Add Panels" button.
- Panels will be automatically added within the defined area.
- Click "Finish Batch Add" to complete.

![Adding Solar Panels](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim4.png)

### Adjusting Orientation
#### Adjust Orientation
- Click the "Adjust Orientation" button.
- Use the sliders to change the orientation and rotation angles of the selected panels.

![Adjusting Orientation](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim5.png)


### Editing Panels
#### Edit Panels
- Click the "Edit Panels" button.
- Select a panel or a batch of panels to edit.
- Use the provided controls to adjust the orientation and position.

### Cancel Operations
#### Cancel Adding Solar Panels
- Click the "Cancel" button to stop adding panels and remove the last placed panel.

#### Cancel Selecting Roof Area
- Click the "Cancel Select Roof Area" button to clear the selected roof points.

## Customer Management
### Add Customer
- Navigate to the "Customers" section.
- Click the "Add Customer" button.
- Fill in the customer details and click "Save."

![Add Customer](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim6.png)
![Customer Management](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim7.png)

### Edit Customer
- Click on a customer from the list.
- Update the customer details and click "Save."

### Delete Customer
- Click on a customer from the list.
- Click the "Delete" button.

## Project Management
### Add Project
- Navigate to the "Projects" section.
- Click the "Add Project" button.
- Fill in the project details including selecting the customer and address.
- Click "Confirm."

![Project Management](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim8.png)
![Add Project ](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim9.png)
![Project](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim10.png)
![Project Add](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim11.png)

### Edit Project
- Click on a project from the list.
- Update the project details and click "Save."

![Edit Project](https://github.com/erhanozalp/Bitirme-Projesi-Fotolar/blob/main/Resim12.png)

## Energy Calculations
### Calculate Energy
- Navigate to the "Energy Calculations" section.
- Select a project or input the necessary parameters for the calculation.
- Click the "Calculate" button to view the results.

## Components
### AddPanel
- Responsible for adding and manipulating individual solar panels on the roof area.

### SimulationTest
- The main simulation component that handles the entire flow of selecting roof areas, adding panels, and editing them.

### Experience
- Handles the rendering of the roof image and the interactive elements for selecting and placing panels.

### AddPanelArea
- Manages the batch addition of panels within a defined roof area.

## Features
- **Interactive Roof Selection**: Select and define roof areas interactively using mouse clicks.
- **Panel Placement**: Add panels individually or in batches within the selected roof area.
- **Panel Orientation**: Adjust the orientation and rotation of the panels.
- **Customer Management**: Add, edit, and delete customer information.
- **Address Management**: Add, edit, and delete addresses.
- **Energy Calculations**: Calculate potential energy generation based on panel placements and project details.

## Troubleshooting

### Common Issues
#### Panels Not Placing Correctly
- Ensure you are placing panels within the defined roof area.
- Check for overlapping panels and adjust accordingly.

#### Editing Not Working
- Ensure the "Edit Panels" mode is activated.
- Select the panels or batches correctly before attempting to edit.

#### Calculation Errors
- Double-check the input parameters for the energy calculations.
- Ensure all necessary data is provided for accurate results.

## FAQ
### How do I reset the roof selection?
- Click the "Cancel Select Roof Area" button to clear the current selection and start over.

### Can I adjust the panel sizes?
- Currently, the application supports fixed panel sizes. Future updates may include adjustable panel sizes.

### How do I report a bug?
- Submit an issue on the GitHub repository with detailed information about the bug.

Thank you for using the Solar Energy Application. For further assistance, contact the support team.
