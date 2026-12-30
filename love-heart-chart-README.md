::: {align="center"}
# LOVE --- Animated Heart-Shaped Chart

A Python project that visualizes a heart-shaped chart with an animated
red curve and a live timer.

`<br>`{=html}

`<img src="love.gif" alt="Animated heart-shaped chart showing the LOVE timer" width="680">`{=html}

`<br>`{=html}`<br>`{=html}

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Chart%20Visualization-11557C?logo=matplotlib&logoColor=white)
:::

------------------------------------------------------------------------

## Overview

**LOVE --- Animated Heart-Shaped Chart** is a Python visualization
project that draws a heart-shaped graph using a red curve. The chart
updates frame by frame, while a timer labelled `LOVE` is displayed above
the graph.

The project uses NumPy for numerical calculations and Matplotlib to
create, display, and animate the chart. It can also export the animation
as a GIF.

## Chart Preview

The chart has a heart-shaped outline formed by a repeating red curve,
with coordinate axes and a live `LOVE` timer.

To display the animated preview on GitHub, upload the generated
`love.gif` file to the same directory as this README.

## Features

-   Heart-shaped chart created with Python
-   Animated red graph curve
-   Live timer displayed on the chart
-   Coordinate axes for the visualization
-   GIF export for sharing the animation

## Technologies Used

  Technology                 Purpose
  -------------------------- ----------------------------------
  Python                     Main programming language
  NumPy                      Numerical calculations
  Matplotlib                 Chart creation and visualization
  Matplotlib FuncAnimation   Updating the chart animation
  ImageMagick                Exporting the animation as a GIF

## Requirements

-   Python 3.x
-   NumPy
-   Matplotlib
-   ImageMagick (required by the script's GIF writer)

## Installation

### 1. Clone the repository

``` bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the project directory

``` bash
cd love-heart-chart
```

### 3. Install the Python libraries

``` bash
pip install numpy matplotlib
```

### 4. Install ImageMagick

The script uses Matplotlib's ImageMagick writer to save the animation.

Download ImageMagick from the official website:

https://imagemagick.org/

## Run the Project

Run your Python source file:

``` bash
python main.py
```

The program displays the animated heart-shaped chart and saves the
animation as:

``` text
love.gif
```

If your Python file has a different name, replace `main.py` with your
actual filename.

## Repository Structure

``` text
love-heart-chart/
├── main.py       # Python source code
├── love.gif      # Generated animated chart
└── README.md     # Project documentation
```

## Notes

-   Keep `love.gif` in the repository root so GitHub can display it in
    the preview section.
-   Make sure ImageMagick is installed before running the script's GIF
    export.
-   The GIF is generated when the Python program runs; it must be
    uploaded to GitHub separately.

## Author

**Naeem Ahmed**\
Computer Science Student

------------------------------------------------------------------------

::: {align="center"}
Created with Python and Matplotlib.
:::
