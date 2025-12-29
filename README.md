# Art Contributions - GitHub Commit Art Generator

Create beautiful art patterns in your GitHub contribution graph by automatically generating commits based on ASCII art templates.

## Overview

This project allows you to create visual patterns in your GitHub contribution graph (the green squares on your profile) by making commits on specific dates. Design your pattern using ASCII art with asterisks (`*`), and the script will automatically generate commits to reproduce that pattern in your contribution history.

## How It Works

1. Create an ASCII art pattern in a file (like `smile2`) where:
   - `*` represents a commit (green square)
   - `x` or any other character represents no commit (empty square)
2. Specify a start date in the `date` file (format: `MM/DD/YYYY`)
3. Run the script to generate commits for each `*` in your pattern
4. The script reads your pattern column by column and creates commits starting from your specified date

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd artcontr
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. **Create your art pattern**: Edit or create a new art file (e.g., `smile2`, `date`, etc.) with your desired pattern:
```
xxxxxxxx
xxx*xxxx
xx*x*xxx
xxx*xxxx
xx*xx*xx
xx**x*xx
xx*x**xx
```

2. **Set your start date**: Edit the `date` file with your desired start date:
```
12/16/2023
```

3. **Configure the script**: Open `commit.py` and modify these variables:
```python
file_to_commit = 'smile2'  # Your art file name
commit_message = 'army days'  # Your commit message
```

4. **Run the script**:
```bash
python commit.py
```

5. **Push to GitHub** (if you want to see the art on your profile):
```bash
git push origin main
```

## Files

- `commit.py` - Main script that generates commits
- `requirements.txt` - Python dependencies
- `date` - Start date for your commit pattern
- `smile2` - Example ASCII art pattern
- `smile` - Another example pattern

## Requirements

- Python 3.6+
- GitPython library
- A Git repository (initialized)

## Notes

- The script creates commits starting from the specified date and increments by one day for each column in your pattern
- Make sure you're in a valid Git repository before running the script
- The commits will be backdated to create the pattern
- This is meant for personal, educational, or artistic purposes

## Example Pattern

```
 xxxxxxxx
 xxx*xxxx     →  Creates a simple smiley face
 xx*x*xxx         pattern in your GitHub
 xxx*xxxx         contribution graph
 xx*xx*xx
 xx**x*xx
 xx*x**xx
```

## License

Feel free to use this project for personal and educational purposes.
