# Spec Delta

## Purpose

Defines observable temperature status color thresholds and display behavior for the Garage Fridge & Temperature Grafana dashboard stat panels.

## ADDED Requirements

### Requirement: Fridge temperature stat threshold color bands
The Fridge Temperature stat panel SHALL display the latest non-null refrigerator reading in degrees Fahrenheit (°F) to one decimal place with background coloring determined by absolute thresholds: red below 31 °F, yellow from 31 °F up to 34 °F (exclusive), green from 34 °F up to 40 °F (exclusive), yellow from 40 °F up to 45 °F (exclusive), and red at or above 45 °F.

#### Scenario: Fridge more than one degree below freezing
- **WHEN** the latest fridge temperature reading is below `31.0 °F` (such as `30.9 °F`)
- **THEN** the Fridge Temperature stat panel background SHALL render red

#### Scenario: Fridge close to freezing
- **WHEN** the latest fridge temperature reading is at least `31.0 °F` and below `34.0 °F` (such as `31.7 °F`)
- **THEN** the Fridge Temperature stat panel background SHALL render yellow

#### Scenario: Fridge in normal operating range
- **WHEN** the latest fridge temperature reading is at least `34.0 °F` and below `40.0 °F` (such as `37.0 °F`)
- **THEN** the Fridge Temperature stat panel background SHALL render green

#### Scenario: Fridge in warm warning range
- **WHEN** the latest fridge temperature reading is at least `40.0 °F` and below `45.0 °F` (such as `42.0 °F`)
- **THEN** the Fridge Temperature stat panel background SHALL render yellow

#### Scenario: Fridge at or above warm critical threshold
- **WHEN** the latest fridge temperature reading is `45.0 °F` or higher
- **THEN** the Fridge Temperature stat panel background SHALL render red

### Requirement: Freezer temperature stat threshold color bands
The Freezer Temperature stat panel SHALL display the latest non-null freezer reading in degrees Fahrenheit (°F) to one decimal place with background coloring determined by absolute thresholds: green below 10 °F, yellow from 10 °F up to 15 °F (exclusive), and red at or above 15 °F.

#### Scenario: Freezer in normal cold range
- **WHEN** the latest freezer temperature reading is below `10.0 °F` (such as `0.0 °F` or `9.9 °F`)
- **THEN** the Freezer Temperature stat panel background SHALL render green

#### Scenario: Freezer in warming warning band
- **WHEN** the latest freezer temperature reading is at least `10.0 °F` and below `15.0 °F` (such as `10.0 °F` or `13.8 °F`)
- **THEN** the Freezer Temperature stat panel background SHALL render yellow

#### Scenario: Freezer at or above critical warm threshold
- **WHEN** the latest freezer temperature reading is `15.0 °F` or higher
- **THEN** the Freezer Temperature stat panel background SHALL render red
