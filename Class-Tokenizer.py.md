# Detailed Description of the Tokenizer Code

The `Tokenizer` class is designed to convert words into numerical representations suitable for machine learning models. It achieves this by mapping each letter to a unique angle between \(0\) and \(2\pi\) and encoding words into matrices with specific numerical patterns.

This document provides a detailed explanation of the code, including mathematical formulations for calculating the float values.

## Overview

The `Tokenizer` class performs the following main tasks:

- **Mapping Letters to Angles**: Creates a mapping of both uppercase and lowercase letters to unique angles between \(0\) and \(2\pi\).
- **Tokenizing Words**: Converts words into a \(26 \times 3\) matrix using the letter-to-angle mapping and specific encoding rules.
- **Data Handling**: Reads input words from `data.json`, processes them, and saves the tokenized data to `train_data.json`.
- **Validation and Error Handling**: Includes methods to check the integrity of input and output data and handles exceptions with specific error codes.

## Letter-to-Angle Mapping

### Alphabet Creation
The class first creates an alphabet that includes both uppercase and lowercase letters:

```python
uppercase_letters = [chr(i) for i in range(ord('A'), ord('Z') + 1)]
lowercase_letters = [chr(i) for i in range(ord('a'), ord('z') + 1)]
alphabet = uppercase_letters + lowercase_letters

alphabet = uppercase_letters + lowercase_letters
This results in an alphabet list containing 52 letters:

['A', 'B', 'C', ..., 'X', 'Y', 'Z', 'a', 'b', 'c', ..., 'x', 'y', 'z']

```

### Mapping to Angles
Each letter is mapped to a unique angle between \(0\) and \(2\pi\) using the following formula:

\[
\theta_i = \frac{2\pi \cdot i}{N}
\]

Where:
- \(\theta_i\) is the angle for the \(i\)-th letter.
- \(i\) is the index of the letter in the alphabet.
- \(N\) is the total number of letters in the alphabet (52 in this case).

#### Example:
For the first letter 'A' (\(i = 0\)):

\[
\theta_0 = \frac{2\pi \cdot 0}{52} = 0
\]

For the last letter 'z' (\(i = 51\)):

\[
\theta_{51} = \frac{2\pi \cdot 51}{52} \approx 6.161012
\]

## Tokenization Process

The `tokenize` method converts a word into a \(26 \times 3\) matrix. The process involves several steps:

### Step 1: Encoding Letters (Rows 0 to 20)
For each letter in the word (up to 21 letters), the method calculates three float values:

- \(f_1\): Angle of the previous letter or a special padding angle if there is none.
- \(f_2\): Angle of the current letter.
- \(f_3\): Angle of the next letter or the padding angle if there is none.

#### Calculations:

1. **Previous Letter Angle (\(f_1\))**:
   \[
   f_1 = 
   \begin{cases} 
      2\pi, & \text{if } i = 0 \text{ (no previous letter)} \\
      \theta_{i-1}, & \text{otherwise}
   \end{cases}
   \]

2. **Current Letter Angle (\(f_2\))**:
   \[
   f_2 = \theta_i
   \]

3. **Next Letter Angle (\(f_3\))**:
   \[
   f_3 = 
   \begin{cases} 
      \theta_{i+1}, & \text{if } i < n - 1 \\
      2\pi, & \text{otherwise (no next letter)}
   \end{cases}
   \]

Where:
- \(\theta_i\) is the angle for the current letter.
- \(n\) is the length of the word.
- \(i\) is the current index in the word.


