module/test/test/tokenizer.py 


# TestTokenizer Unit Test Class Documentation

## Overview
The `TestTokenizer` class is a comprehensive unit test suite for testing the functionality of the `Tokenizer` class. It verifies each core function of the `Tokenizer` class, including input validation, word tokenization, data conversion, and error handling. Using the `unittest` framework, it ensures that the `Tokenizer` behaves as expected under various scenarios, such as handling invalid input data, generating correct letter-to-angle mappings, and checking file handling. 

Each test method targets specific functionality or potential edge cases, providing a thorough evaluation of the `Tokenizer` class's performance.

### Key Elements of `TestTokenizer`
- **Setup and Teardown**: Establishes a testing environment with necessary test directories and files. Cleans up after tests by removing test files and directories.
- **Data Validation**: Ensures that input and output data meet expected formats.
- **Error Handling**: Verifies that `TokenizerError` exceptions are raised with the correct error codes in various failure scenarios.
- **Logging and Configuration**: Tests proper setup of logging as specified in the test configuration.
- **Matrix Encoding**: Checks that words are encoded into the correct matrix format.

## Key Methods

### `setUp()`
Sets up the environment for each test:
- Creates a `Tokenizer` instance.
- Sets up test file paths (`test_input_path`, `test_output_path`, `test_config_path`) and ensures directories exist.
- Overrides `Tokenizer` attributes with test paths and reconfigures logging using a test config file.

### `tearDown()`
Cleans up by removing test directories and files after each test completes.

### `test_create_alphabet()`
Validates that `Tokenizer.create_alphabet()` correctly generates the alphabet list containing both uppercase and lowercase letters.

### `test_create_letter_angle_mapping()`
Checks that each letter is correctly mapped to a unique angle between 0 and 2π. Ensures each angle is calculated accurately within a tolerance of five decimal places.

### `test_tokenize_word()`
Tests that a single word is correctly tokenized into a 26x3 matrix:
- Checks that the correct angles for previous, current, and next letters are stored.
- Verifies matrix shape is correct.

### `test_tokenize_long_word()`
Ensures that words longer than 21 characters are handled correctly, limiting the matrix to 26 rows and ensuring only the first 26 letters are processed.

### `test_check_input_data_valid()`
Tests the `check_input_data()` method to confirm that valid input data is correctly identified.

### `test_check_input_data_invalid()`
Tests invalid input data scenarios:
- Checks missing required keys (`training_data`).
- Verifies that invalid data structures are correctly flagged.

### `test_convert_input_data()`
Tests conversion of input data:
- Confirms that converted data is saved to `train_data.json`.
- Checks that `training_data` key and entries are correctly structured in the output file.

### `test_check_converted_data_valid()`
Confirms that valid converted data is recognized correctly.

### `test_check_converted_data_invalid()`
Checks for handling of invalid data in the converted output, such as missing or malformed entries.

### `test_tokenize_non_alpha_word()`
Tests that words containing non-alphabetic characters raise `TokenizerError` with the expected error code (1001).

### `test_tokenize_empty_word()`
Tests handling of an empty word by verifying that the resulting matrix is filled with zeros.

### `test_tokenize_special_characters()`
Tests tokenization of a word containing special characters, expecting an error with code 1001.

### `test_error_handling()`
Tests that specific error codes are raised for missing files, ensuring that `TokenizerError` with code 1002 is raised if the input file is missing.

### `test_logging_setup()`
Verifies that logging is configured correctly, pointing to the specified test log file `test_tokenizer.log`.

### `test_padding_angle()`
Ensures that the padding angle is correctly set to 2π.

### `test_letter_not_in_mapping()`
Tests tokenization of a word with characters not in the alphabet, such as emojis, and expects a `TokenizerError` with code 1001.

### `test_tokenize_mixed_case_word()`
Confirms that words with mixed uppercase and lowercase letters are correctly tokenized, verifying that the mapping is case-sensitive.

### `test_duplicate_words_in_input()`
Tests that duplicate words in the input data are only processed once, ensuring no duplicate entries in the output.

### `test_long_word_truncation()`
Verifies that words longer than 26 characters are truncated in the matrix, with rows beyond the 26th filled with zeros.

## Error Code Table

| Error Code | Description                                                        |
|------------|--------------------------------------------------------------------|
| 1000       | Failed to set up logging due to missing or invalid configuration.  |
| 1001       | Non-alphabetic or invalid character detected in tokenization.      |
| 1002       | Input data file is missing.                                        |
| 1003       | Missing `training_data` section in input data.                     |
| 1004       | Invalid format: `training_data` is not a list.                     |
| 1005       | Non-string or malformed word found in `training_data`.             |
| 1006       | Invalid matrix structure in output data.                           |
| 1007       | Unexpected error during input data validation.                     |
| 1008       | Unexpected error during data conversion.                           |
| 1009       | Missing output data file.                                          |
| 1010       | Missing `training_data` section in output data.                    |
| 1011       | Output data file is empty.                                         |
| 1013       | Invalid JSON structure in the output file.                         |
| 1014       | Unexpected error during output data validation.                    |

## Usage Example

To run all tests in `TestTokenizer`, navigate to the directory containing the test file and execute:
```bash
python -m unittest test_tokenizer.py
