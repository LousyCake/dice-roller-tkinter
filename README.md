# Dice Roller

A minimal desktop dice roller built with Python and Tkinter. The application simulates rolling two six-sided dice and displays both results in the interface.

## Features

- Roll two six-sided dice in one action.
- Display each die's result separately.
- Clear the displayed result.
- Simple desktop interface with no third-party Python dependencies.

## Technology

- **Language:** Python 3
- **GUI:** Tkinter
- **Randomization:** Python `random` module

## Screenshots

![Dice roller interface](img/1.png)

![Dice roll result](img/2.png)

![Application view](img/3.png)

## Prerequisites

- Python 3 installed.
- Tkinter available in the Python installation.

On some Linux distributions, Tkinter may need to be installed separately through the package manager.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/LousyCake/dice-roller-tkinter.git
   cd dice-roller-tkinter
   ```

2. Run the application:

   ```bash
   python DiceRoller.py
   ```

   If your system uses `python3`:

   ```bash
   python3 DiceRoller.py
   ```

## Usage

1. Select **Roll Dice** to generate two values.
2. The application displays the result for Dice 1 and Dice 2.
3. Select **Clear Result** to remove the displayed values.
4. Roll again to generate a new pair.

## Implementation notes

The application is implemented in `DiceRoller.py`. The `DiceRollerApp` class creates the Tkinter interface and handles the roll and clear actions. Each die is selected independently from the values 1 through 6.

## License

See [LICENSE](./LICENSE) for details.
