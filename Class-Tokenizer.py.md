
## Project Information
- **Project:** LILY-QML
- **Version:** 1.1.2 LLY-DML
- **Author:** Leon Kaiser
- **Contact:** info@lilyqml.de
- **Website:** [www.lilyqml.de](http://www.lilyqml.de)

## Overview
The `Tokenizer` class is designed to convert words into a structured matrix format using a unique encoding scheme, which represents each letter in the word as angles mapped to positions in a 26x3 matrix. This class is highly modular and includes robust logging, error handling through custom exceptions, and data validation functions. The core functionality involves generating a matrix representation for each word, storing this representation in a JSON file, and verifying data consistency.

## Key Features
- **Logging**: Configurable logging to record processing and errors, enhancing traceability and debugging.
- **Letter-to-Angle Mapping**: A custom mapping assigns each alphabet letter a unique angle, used to encode the letters into a structured format.
- **Data Validation**: Checks for input data integrity and verifies that output data matches the expected format.
- **Matrix Encoding**: Each word is converted to a 26x3 matrix representing letter positions, creating a structured dataset.

## Core Attributes and Data Structures

### Attributes

| Attribute           | Type      | Description                                                                                             |
|---------------------|-----------|---------------------------------------------------------------------------------------------------------|
| `logger`            | `Logger`  | Logging object for detailed recording of processing steps and errors.                                   |
| `alphabet`          | `list`    | List containing uppercase and lowercase letters used in encoding.                                       |
| `letter_to_angle`   | `dict`    | Dictionary mapping each letter in the alphabet to a unique angle between 0 and 2π.                     |
| `padding_angle`     | `float`   | Special angle value (2π) used for padding empty or missing positions in the matrix.                    |
| `input_data_path`   | `str`     | Path to the JSON file `data.json` where the raw input data (words) is stored.                          |
| `output_data_path`  | `str`     | Path to the JSON file `train_data.json` where the converted matrix representations are stored.         |

### Data Structures

#### Alphabet and Letter-to-Angle Mapping
- **`alphabet` (List)**: A list of uppercase and lowercase letters combined to cover the entire alphabet.
- **`letter_to_angle` (Dictionary)**: Maps each letter in `alphabet` to a unique angle calculated based on its position. This structure is key for translating letters to numerical values that can be stored in the matrix.

#### Matrix (26x3)
Each word is encoded into a 26x3 NumPy array where each row represents a letter position and each column represents:
1. The angle for the previous letter (or padding if there is none).
2. The angle for the current letter.
3. The angle for the next letter (or padding if there is none).

### File Structure

| File Path            | Description                                                                                |
|----------------------|--------------------------------------------------------------------------------------------|
| `var/config.json`    | Configuration file containing logging information, including the log filename.             |
| `var/train/data.json`| JSON file storing the list of input words under the key `training_data`.                   |
| `var/train/train_data.json` | JSON file where the processed data (matrix representations) are stored as a list.   |

## Methods

### `__init__()`
The initializer sets up logging, loads configuration settings from `config.json`, initializes the alphabet and letter-to-angle mapping, and defines paths for input and output files.

### `setup_logging()`
Configures logging based on `config.json`. If the file is missing, a default `tokenizer.log` file is created.
- **Data Used**: `config.json`
- **Logged Information**: Configuration status, errors if logging setup fails.

### `create_alphabet()`
Creates a combined alphabet list with uppercase and lowercase letters, used as a reference for letter encoding.

### `create_letter_angle_mapping()`
Maps each letter in the alphabet to a unique angle in radians using a uniform distribution across 0 to 2π. This dictionary is essential for encoding each letter in the matrix format.
- **Data Structure Used**: `letter_to_angle` dictionary.
- **Logged Information**: Status of the mapping creation and the number of letters processed.

### `tokenize(word)`
Converts a word into a 26x3 matrix using a custom encoding scheme. The word’s letters are encoded into the matrix rows, each row representing the previous, current, and next letters as angles.
- **Data Structures Used**: 26x3 matrix, `letter_to_angle` dictionary for letter-to-angle lookups.
- **Process**:
  - Encode up to 21 letters with their direct context (previous and next letters).
  - Fill remaining rows up to the 21st position with repeated values from earlier letters.
  - If the word length exceeds 21, letters after the 21st are encoded similarly in the matrix.
- **Logged Information**: Progress of encoding each letter, matrix rows filled, and any encoding errors.

### `check_input_data()`
Validates `data.json` to ensure the file exists, contains a list of words, and each word adheres to the format requirements (alphabetic characters only).
- **Data Structure Used**: Input data in JSON format.
- **Logged Information**: File validation status, missing sections, and data format errors.

### `convert_input_data()`
Processes and converts each word from `data.json` to a matrix, then saves it in `train_data.json`. It avoids duplicating previously converted words by checking against existing data.
- **Data Structures Used**: JSON structure for both input and output data.
- **Logged Information**: Newly processed words, skipped duplicates, and output file save status.

### `check_converted_data()`
Verifies that `train_data.json` contains valid entries, with each entry being a dictionary containing `word` and `matrix` keys. Checks if each matrix has 26 rows.
- **Data Structure Used**: Output JSON data.
- **Logged Information**: Data validation status, errors related to missing or malformed entries.

## Error Handling

The `TokenizerError` class is a custom exception designed to handle and report specific errors. Each error is identified by an error code.

### Error Codes

| Error Code | Error Description                                                   |
|------------|---------------------------------------------------------------------|
| 1000       | Failed to set up logging due to configuration issues or missing files. |
| 1001       | Failed to tokenize the word due to an unexpected processing error.   |
| 1002       | `data.json` input file is missing.                                  |
| 1003       | `training_data` section is missing in `data.json`.                  |
| 1004       | `training_data` is not a list in `data.json`.                       |
| 1005       | A non-string or malformed word found in `data.json`.                |
| 1006       | A word contains invalid characters (non-alphabetical).              |
| 1007       | Unexpected error during `check_input_data`.                         |
| 1008       | Unexpected error during `convert_input_data`.                       |
| 1009       | `train_data.json` output file is missing.                           |
| 1010       | `training_data` section is missing in `train_data.json`.            |
| 1011       | `train_data.json` is empty.                                         |
| 1013       | Invalid JSON in `train_data.json`, or unexpected format.            |
| 1014       | Unexpected error during `check_converted_data`.                     |

## Example Usage

1. **Initialization**:
    ```python
    tokenizer = Tokenizer()
    ```

2. **Tokenize a Word**:
    ```python
    matrix = tokenizer.tokenize("example")
    ```

3. **Convert All Data**:
    ```python
    tokenizer.convert_input_data()
    ```

4. **Check Data Integrity**:
    ```python
    valid = tokenizer.check_input_data()
    ```

## Dependencies
- **Libraries**: 
  - `numpy`: Used for creating and manipulating the 26x3 matrix.
  - `json`: For reading and writing JSON files.
  - `os`: For checking file existence and paths.
  - `logging`: To manage log records.

