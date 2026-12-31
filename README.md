# Password Coach

A command-line tool that evaluates password strength from an attacker's perspective and provides recommendations to improve password security. It never displays, saves or sends the original password.

**Built for:** Workora Cyber Security Internship – Task 1 (Password Strength Checker)

## What it does

- Checks password policies: minimum length, character types and username restrictions.
- Calculates theoretical character-set entropy.
- Detects common words, including look-alike substitutions such as @ for a.
- Identifies sequential characters, repeated characters, keyboard patterns and years.
- Checks passwords against a sample breached-password database.
- Calculates the cheapest guessing strategy using dynamic programming.
- Estimates password-cracking time.
- Classifies passwords as Weak, Moderate, Strong or Exceptional.
- Generates actionable security recommendations.
- Analyses multiple practice passwords and exports results without storing the original passwords.

## Screenshots

### Weak password
![Weak password result](screenshots/weak.png)

### Moderate password
![Moderate password result](screenshots/moderate.png)

### Strong password
![Strong password result](screenshots/strong.png)

### Automated tests
![Automated test results](screenshots/tests.png)

### Practice dataset analysis
![Practice dataset results](screenshots/practice-results.png)

## Run it

1. Install Python 3.10 or newer.
2. Navigate to the `starter` directory.
3. Rate a password:

   ```bash
   python coach.py
   ```

4. Analyse the practice passwords:

   ```bash
   python coach.py --file data/practice-passwords.csv
   ```

5. Generate a CSV report:

   ```bash
   python coach.py --file data/practice-passwords.csv --report results.csv
   ```

6. Run automated tests:

   ```bash
   python check.py
   ```

## How I checked it

- Executed `python check.py` and successfully passed all 15 automated checks.
- Tested the application using the supplied practice dataset containing 21 fictional passwords.
- Checked password policy validation, entropy calculation, pattern detection and breach detection.
- Generated `results.csv` containing all 21 analysis results.
- Tested password recommendations and estimated offline guessing times.

## Use it responsibly

Test only your own passwords and the supplied practice files. The tool is designed for educational password-strength evaluation. It does not store or transmit passwords, and the practice datasets in `data/` contain fictional examples.

## What this project taught me

Through this project, I learned how password entropy, brute-force attacks, dictionary attacks and pattern recognition affect password security. I also gained practical experience implementing password analysis algorithms, using dynamic programming to calculate guessing costs, and writing automated tests in Python. This project helped me understand how attackers exploit predictable passwords and how security tools can help users create stronger credentials.