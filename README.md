# Python 101: Your Complete Beginner's Guide

Code and screenshots for my Dev.to article **"Python 101: Your Complete Beginner's Guide from Setup to Running Programs"**.

📖 **Read the article:** [PASTE YOUR DEV.TO LINK HERE](https://dev.to/jkisutsa/-python-101-your-complete-beginners-guide-from-setup-to-running-programs-34hf)

The article follows my first week of learning Python for data analytics: setting up tools, variables, data types, input and output, strings, operators, conditionals, and a small shop order summary project. Every code example and screenshot from the article is in this repository.

## What's inside

```
python-101-beginners-guide/
├── README.md
├── hello.py                     # first script, run from VS Code
├── notebooks/
│   ├── day1_basics_collab.ipynb # Google Colab "Hello" notebook
│   └── codes.ipynb              # all article examples, one per cell
└── screenshots/                 # proof that each example runs
```

## Code map

Every example in `notebooks/codes.ipynb` is one cell, in the same order as the article.

| Cell | Topic | What it shows |
|---|---|---|
| 1 | Variables | Assignment and reassignment |
| 2 | Variables | Swapping two values without a third variable |
| 3 | Data types | `"300" * 3` repeats text, `int("300") * 3` calculates |
| 4 | Input and output | `input()`, casting and f-string formatting |
| 5 | Strings | Slicing an order ID |
| 6 | Strings | `.strip()` must be saved back |
| 7 | Strings | Chaining methods to clean `"KES 17,500.00"` |
| 8 | Operators | `//` and `%` for hours and minutes |
| 9 | Operators | The missing-brackets average bug |
| 10 | Conditionals | `if` / `elif` / `else` grading |
| 11 | Mini project | Shop order summary receipt |

## How to run

1. Install Python 3.14 or newer from [python.org](https://www.python.org/downloads/).
2. Clone this repository:
   ```bash
   git clone https://github.com/kisutsajack-ai/python-101-beginners-guide.git
   cd python-101-beginners-guide
   ```
3. Run the script:
   ```bash
   python hello.py        # Windows
   python3 hello.py       # macOS / Linux
   ```
4. For the notebooks, open `notebooks/codes.ipynb` in VS Code (with the Python and Jupyter extensions) or upload it to [Google Colab](https://colab.research.google.com). The `input()` cell asks you to type a number of units and a price.

## Screenshots

### Setup

**Google Colab: first program**

![Colab Hello output](screenshots/01_collab_hello.png)

**Checking the Python version**

![Python version in the terminal](screenshots/02_python_version.png)

**VS Code running `hello.py`**

![VS Code hello.py](screenshots/03_vs_code_hello.png)

### Core concepts

**Variables**

![Variables](screenshots/04_variables.png)

**Data types: text versus numbers**

![Data types](screenshots/05_data_types.png)

**Python keywords**

![Keywords](screenshots/keywords.png)

### Input and output

![Input prompt for units](screenshots/06a_input_units_sold.png)

![Input prompt for price](screenshots/06b_input_price.png)

![Formatted total](screenshots/06c_output.png)

### Strings

![Slicing](screenshots/07a_string_cleaning.png)

![Cleaning an amount](screenshots/07b_string_cleaning.png)

### Operators

![Operators](screenshots/08_operators.png)

### Conditionals

![Conditionals](screenshots/09_conditions.png)

### Mini project: shop order summary

![Receipt output](screenshots/10_receipt_output.png)

## Beginner cheat sheet

The mistakes that caught me out first, and the fix for each.

| Task | Do this | Not this |
|---|---|---|
| Calculate with text numbers | `int("300") * 3` gives `900` | `"300" * 3` gives `300300300` |
| Use `input()` values in maths | `int(input("Units: "))` | `input("Units: ") + 5` raises `TypeError` |
| Clean text | `name = name.strip()` | `name.strip()` on its own (result is thrown away) |
| Remove commas before casting | `.replace(",", "")` then `float()` | `int("1,500")` raises `ValueError` |
| Round a decimal | `round(9.99)` gives `10` | `int(9.99)` gives `9` |
| Average of three numbers | `(a + b + c) / 3` | `a + b + c / 3` |
| Compare two values | `if score == 74:` | `if score = 74:` |
| Hours and minutes | `minutes // 60` and `minutes % 60` | Dividing with `/` and guessing the rest |
| Naming variables | `total_revenue`, `monthly_spend` | `x`, `list`, `sum` |
| Swap two values | `a, b = b, a` | Using a third variable |

## Author

Jack Kisutsa. Written as part of the LuxDevHQ Python for Data Analytics course.
