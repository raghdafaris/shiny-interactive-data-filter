# Shiny Interactive Data Filter

A small R Shiny web app for exploring a car fuel-economy dataset (`ggplot2::mpg`). Users filter the table interactively by manufacturer, transmission and number of cylinders. The repository also includes a short slide presentation describing the app.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Features
- Three drop-down filters that combine.
- An interactive, searchable and sortable data table (`DT`).
- An ioslides presentation (`myapp/mypresentation.Rmd`).

## How to run
```r
shiny::runApp("myapp")
```
Requires `shiny`, `ggplot2` and `DT`.

**Tools:** R · Shiny · DT

<sub>Built on the official Shiny gallery "Basic DataTable" example.</sub>
