::: {align="center"}
# Python Digital Clock

A real-time digital clock built with Python Turtle Graphics.

`<br>`{=html}

```{=html}
<!-- Add a screenshot of the clock output to the repository and update the image path below. -->
```
`<img src="clock-preview.png" alt="Python Turtle digital clock preview" width="720">`{=html}

`<br>`{=html}`<br>`{=html}

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Graphics](https://img.shields.io/badge/Graphics-Turtle-2E8B57)
![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library-success)
:::

------------------------------------------------------------------------

## Overview

This project displays the current time as a colourful digital clock
using Python's built-in Turtle Graphics module.

The clock draws each digit with line segments and updates automatically
every second. It displays hours, minutes, and seconds, with Chinese
characters used as separators and labels.

## Features

-   Displays the current local time
-   Shows hours, minutes, and seconds
-   Draws digits using Turtle Graphics
-   Uses different colours for the time sections
-   Refreshes automatically every second
-   Uses Python's standard library; no external packages are required

## Built With

  Module     Purpose
  ---------- ------------------------------------
  `turtle`   Draws the digital clock
  `time`     Reads and formats the current time

## Requirements

-   Python 3.x
-   A graphical desktop environment that supports Turtle Graphics

No third-party Python packages are needed.

## Run the Project

1.  Save the code in a file named `main.py`.
2.  Open a terminal in the project directory.
3.  Run:

``` bash
python main.py
```

A Turtle Graphics window will open and display the live clock.

To stop the program, close the Turtle Graphics window.

## How It Works

-   `drawGap()` creates spacing between line segments.
-   `drawLine()` draws or skips a segment.
-   `drawDigit()` selects the segments needed to display a number.
-   `drawDate()` draws the formatted time and its labels.
-   `init()` configures the Turtle drawing window.
-   `main()` refreshes the clock once per second.

## Project Structure

``` text
python-digital-clock/
├── main.py          # Digital clock source code
├── clock-preview.png # Optional screenshot of the output
└── README.md        # Project documentation
```

## Preview Image

To add a preview to this README:

1.  Run the program.
2.  Take a screenshot of the Turtle Graphics window.
3.  Save the screenshot in the repository root as `clock-preview.png`.

GitHub will then display the screenshot at the top of this page.

## Author

**Naeem Ahmed**\
Computer Science Student

------------------------------------------------------------------------

::: {align="center"}
Built with Python Turtle Graphics.
:::
