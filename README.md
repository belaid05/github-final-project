# Simple Interest Calculator

## Description and Purpose
This project contains a straightforward Bash script designed to calculate **Simple Interest**. Its primary purpose is to serve as an educational tool and a sample script to demonstrate basic input handling, arithmetic operations, and floating-point math in Bash using the `bc` utility. 

*Note: As stated in the script comments, this is for sample purposes only and is not intended for production use.*

## How It Works
The script calculates simple interest using the standard financial formula:

**Simple Interest = (Principal × Time × Rate) / 100**

When executed, the script interactively prompts the user for three values:
1. **`p`**: The principal amount (the initial loan or investment).
2. **`t`**: The time period in years.
3. **`r`**: The annual rate of interest (as a percentage).

The script then pipes these variables into the `bc` (Basic Calculator) command-line utility with `scale=2` to ensure the final interest calculation is accurately computed and rounded to two decimal places. 

## Usage Instructions

### Prerequisites
Make sure you have `bc` installed on your Unix/Linux system, as the script relies on it for decimal calculations. Most systems have it pre-installed.

### Running the Script
1. Save the script to a file (for example, `simple_interest.sh`).
2. Make the script executable by running the following command in your terminal:
   ```bash
   chmod +x simple_interest.sh
   ```
3. Execute the script:
   ```bash
   ./simple_interest.sh
   ```

### Example Run
Here is an example of what the interaction looks like in the terminal:
```console
$ ./simple_interest.sh
Enter the principal:
1000
Enter time period in years:
5
Enter rate of interest per year:
4.5
The simple interest is: 
225.00
```

## Authors
* Upkar Lidder (IBM)
* belaid05
