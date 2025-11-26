# Test Suite Overview

The project includes two main groups of JUnit tests:

**1. Parser Tests (ParserTests)**

> Verifies:

> * CSV parsing

> * JSON parsing

> * XML parsing

> * Validation of categories, values, and answer fields

**2. Game Engine Tests (GameEngineTests)**

> Ensures:

> * Correct/incorrect answer evaluation

> * Score calculations

> * Turn advancement

> * Proper event generation

> * Game-over detection

# Test Results

> All included JUnit tests pass:

> * File parsers correctly load all sample data files

> * Score logic matches Jeopardy rules

> * Turns rotate properly

> * Game ends when all questions are used

> * No crashes for invalid input in standard scenarios

You can run the test suite using:

> mvn test