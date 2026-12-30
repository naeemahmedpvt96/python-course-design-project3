# Python Turtle Analog Clock

## Project Overview

**Python Turtle Analog Clock** is a desktop clock application built with
Python's standard `turtle` graphics module. It draws an analog clock
face, displays three moving clock hands, and shows the current weekday
and date.

The program uses the computer's local date and time. It refreshes the
display continuously, creating a live clock animation.

## Project Objectives

This project demonstrates how to use Python to:

-   Create graphics with the `turtle` module.
-   Define and reuse functions to organize a program.
-   Create custom turtle shapes for the clock hands.
-   Work with date and time values using the `datetime` module.
-   Calculate angles to represent the current time.
-   Use a timer callback to update an animation repeatedly.

## Features

-   **Analog clock face:** Draws 60 marks around the clock.
-   **Three clock hands:** Displays separate second, minute, and hour
    hands.
-   **Live time updates:** Updates the hands every 100 milliseconds.
-   **Weekday display:** Shows the current weekday in Chinese.
-   **Date display:** Shows the current date in Chinese date format.
-   **Automatic operation:** Uses the system's current local time
    without requiring manual input.

## Technologies and Requirements

  Item         Purpose
  ------------ ---------------------------------------------
  Python 3     Main programming language
  `turtle`     Drawing the clock and animating its hands
  `datetime`   Reading the current date and time
  Tk support   Provides the graphics window used by Turtle

The program uses Python standard-library modules, so no third-party
Python packages are required. The Python installation must include Tk
support for the Turtle graphics window.

## Project Structure

Save the program in a file named `clock.py`.

``` text
Python-Turtle-Analog-Clock/
├── clock.py
└── README.md
```

## How the Program Works

The application is organized into small functions. Each function has a
specific responsibility, making the program easier to understand and
maintain.

### 1. Importing Modules

``` python
import turtle
import datetime
```

-   `turtle` provides drawing commands, custom shapes, movement, and
    animation.
-   `datetime` provides access to the computer's current date and time.

### 2. Moving Without Drawing --- `move(distance)`

This function temporarily lifts the turtle's pen, moves it forward, and
puts the pen down again.

It is useful when the turtle needs to change position without drawing an
unwanted line. The function is reused while drawing the clock marks.

### 3. Creating Clock-Hand Shapes --- `createHand(name, length)`

This function creates a custom polygon shape for a clock hand.

Its main operations are:

1.  Reset the turtle drawing state.
2.  Move to the starting position.
3.  Begin recording a polygon.
4.  Draw a line to define the hand's length.
5.  Finish and retrieve the polygon.
6.  Register the polygon under the supplied shape name.

The registered shapes can then be assigned to separate Turtle objects
for the second, minute, and hour hands.

### 4. Drawing the Clock Face --- `createClock(radius)`

This function creates the circular arrangement of clock marks.

The `for` loop runs 60 times. On every iteration, the turtle moves to
the clock's outer area and draws a mark:

-   Every fifth position receives a longer mark to indicate an hour.
-   The other positions receive a small dot to indicate a minute.

After each mark, the turtle turns right by 6 degrees. Since a full
circle is 360 degrees, 60 equal divisions produce:

\[ 360\^`\circ `{=tex}`\div 60`{=tex} = 6\^`\circ`{=tex} \]

### 5. Getting the Weekday --- `getWeekday(today)`

This function receives a `datetime` object and uses its `weekday()`
method to identify the day of the week.

Python numbers weekdays from Monday (`0`) through Sunday (`6`). The
function uses that number as an index in a list of Chinese weekday
names.

### 6. Formatting the Date --- `getDate(today)`

This function receives a date-time object and returns the year, month,
and day as a formatted string.

The output follows this format:

``` text
YYYY年MM月DD日
```

The actual values come from `today.year`, `today.month`, and
`today.day`.

### 7. Updating the Clock --- `startTick(...)`

This is the main clock-update function. It reads the current time and
calculates the direction of each hand.

#### Reading the current time

``` python
today = datetime.datetime.today()
second = today.second + today.microsecond * 1e-6
minute = today.minute + second / 60.
hour = (today.hour + minute / 60) % 12
```

The program includes fractional seconds, minutes, and hours. This allows
the hands to move smoothly rather than changing only at whole-number
intervals.

#### Calculating hand angles

The clock face is divided into 360 degrees:

-   The second hand moves 6 degrees for each second.
-   The minute hand moves 6 degrees for each minute.
-   The hour hand moves 30 degrees for each hour.

The corresponding calculations are:

\[ `\text{Second angle}`{=tex} = 6 `\times `{=tex}`\text{second}`{=tex}
\]

\[ `\text{Minute angle}`{=tex} = 6 `\times `{=tex}`\text{minute}`{=tex}
\]

\[ `\text{Hour angle}`{=tex} = 30 `\times `{=tex}`\text{hour}`{=tex} \]

The code applies these angles with `setheading()`:

``` python
second_hand.setheading(6 * second)
minute_hand.setheading(6 * minute)
hour_hand.setheading(12 * hour)
```

**Note:** The original code uses `12 * hour` for the hour-hand
direction. This line is preserved as written in the program; the
conventional 12-hour clock angle calculation is `30 * hour`.

#### Displaying weekday and date

The `printer` Turtle object writes the weekday, date, and the numbers
`12`, `3`, `6`, and `9` at selected positions around the clock.

The program temporarily disables automatic drawing updates with
`turtle.tracer(False)` while updating the display, then enables them
again with `turtle.tracer(True)`.

#### Scheduling the next update

``` python
turtle.ontimer(
    lambda: startTick(second_hand, minute_hand, hour_hand, printer),
    100
)
```

The timer schedules another call to `startTick()` after 100
milliseconds. This repeated callback keeps the clock running.

### 8. Initializing the Application --- `start()`

The `start()` function prepares and launches the complete clock.

Its responsibilities include:

1.  Disabling intermediate drawing updates during setup.
2.  Setting the Turtle drawing mode to `logo`.
3.  Creating the three custom hand shapes.
4.  Creating separate Turtle objects for the second, minute, and hour
    hands.
5.  Applying the registered shapes and setting their drawing speeds.
6.  Creating a Turtle object for displaying text.
7.  Drawing the clock face with a radius of 160.
8.  Enabling drawing updates.
9.  Starting the clock-update function.
10. Keeping the graphics window active with `turtle.mainloop()`.

### 9. Program Entry Point

``` python
if __name__ == '__main__':
    start()
```

This condition checks whether the file is being executed directly. If it
is, the `start()` function launches the application.

## How to Run the Project

### Step 1 --- Check Python

Make sure Python 3 is installed on your computer.

Check the installation with:

``` bash
python --version
```

### Step 2 --- Save the Code

Save the complete program as:

``` text
clock.py
```

### Step 3 --- Open the Project Folder

Open a terminal or command prompt in the directory where `clock.py` is
saved.

### Step 4 --- Run the Application

Use:

``` bash
python clock.py
```

If your system uses `python3`, run:

``` bash
python3 clock.py
```

A Turtle graphics window should open and display the clock.

### Step 5 --- Close the Application

Close the Turtle graphics window to stop the application.

## Important Python Concepts Demonstrated

  -----------------------------------------------------------------------
  Concept                             Where It Is Used
  ----------------------------------- -----------------------------------
  Modules and imports                 `turtle` and `datetime`

  Function definition                 `def move()`, `def createClock()`,
                                      and other functions

  Parameters                          `distance`, `radius`, `name`, and
                                      `length`

  Loops                               The 60-iteration loop in
                                      `createClock()`

  Conditional statements              Checking `i % 5 == 0`

  Lists and indexing                  Selecting the weekday name

  Objects                             Creating Turtle objects for the
                                      clock hands and text

  Date and time handling              Reading the current system time

  Lambda function                     Scheduling the next clock update

  Recurring callbacks                 Using `turtle.ontimer()`
  -----------------------------------------------------------------------

## Conclusion

The Python Turtle Analog Clock is a practical example of combining
graphics, functions, loops, conditional statements, object-oriented
features, and date-time processing in one Python application.

By separating the program into reusable functions, the code demonstrates
a clear structure for creating and managing a simple animated graphical
application.

## Author

**CharLes**
