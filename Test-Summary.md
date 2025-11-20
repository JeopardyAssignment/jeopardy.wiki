# **Test Files Summary**

The project's automated test suite is composed of unit, integration, and functional tests for the Jeopardy application. The tests validate command execution, player interactions, question loading from multiple file formats, activity logging, and multi-format report generation. All tests execute successfully in the provided environment, with expected behaviour confirmed through assertions on state changes, object construction, score handling, and file output.

## Test Results:
All test classes execute without errors. Unit tests confirm individual methods behave as expected, integration tests validate end-to-end game flows, and report generation produces outputs in all supported formats. No regressions or unexpected behaviour were observed.

## Test Coverage:
The suite covers core logic (commands, game engine, players), data models (questions, activity logs), file loaders (CSV, JSON, XML), and reporting modules (CSV, TXT, PDF, DOCX). This ensures both individual components and overall system behaviour are validated.

## Limitations:
PDF generation tests depend on system fonts and may fail in environments without the required resources. File-writing tests create temporary outputs that must be cleaned up.



# - **`src/test/java/com/jeopardy/command/commandTest.java`**
  - **Location:** `src/test/java/com/jeopardy/command/commandTest.java`

Purpose: Unit-level tests for command objects and Player command execution.

Key methods tested:
**SelectQuestionCommand.execute(), AnswerQuestionCommand.execute(),**
**Player.setCommand(), Player.doCommand().**

Assertions:
**Commands execute without exceptions; Player handles null commands safely; both correct and incorrect answers are evaluated.**

Fixtures/setup:
* Creates Player objects and constructs a Question using reflection to set private fields.

Common failures & fixes:

* NPE due to incorrect reflection field names → verify private field mappings.

* Command exceptions → ensure engine state is correctly initialized.


# - **`src/test/java/com/jeopardy/game/GameIntegrationTest.java`**
  - **Location**: `src/test/java/com/jeopardy/game/GameIntegrationTest.java`
 Purpose: Integration tests validating end-to-end game behaviour across GameEngine, GameState, GameSettings, and player interactions.

Key scenarios tested:
* Category selection, question selection, question answering, score calculation, player list management, and turn-based progression.

Important assertions:
* Correct aggregated score values, accurate player count, non-null current player during gameplay, and smooth full game flow without errors.

Fixtures/setup:
* Creates a fresh GameEngine.Instance(), initializes Player objects, and constructs a test Question using reflection to populate private fields. Progress logs are printed for debugging visibility.

Common failures & recommended fixes:

* State leakage between tests: Reset singleton instances (e.g., GameEngine) before each run or use isolated JVM execution.

* Incorrect score results: Re-check GameState.addScore() logic and ensure correct initial state setup.



# - **`src/test/java/com/jeopardy/logging/ActivityLogBuilderTest.java`**
  - **Location**: `src/test/java/com/jeopardy/logging/ActivityLogBuilderTest.java`
Purpose: Unit tests verifying the correctness of the ActivityLogBuilder fluent interface and the proper construction of ActivityLog objects.

Key methods exercised:
* Builder setters (setCaseId, setPlayerId, setActivity, etc.), setTimestamp(), createActivityLog(), and reset() for reuse.

Important assertions:
* The constructed ActivityLog contains the expected field values, the timestamp is within a valid and recent window, and the builder successfully resets without retaining stale data.

Common failures & recommended fixes:

* Timestamp sensitivity: Time-based assertions may fail due to millisecond differences—use a 1–2 second tolerance window or redesign tests to avoid overly strict timestamp comparisons



# - **`src/test/java/com/jeopardy/logging/ActivityLogTest.java`**
  - **Location**: `src/test/java/com/jeopardy/logging/ActivityLogTest.java`
  Purpose: Unit tests verifying the correctness of the ActivityLog data model and its CSV output formatting.

Key methods exercised:
* toCSVString() for CSV generation, along with direct field access checks for value accuracy.

Important assertions:
* The generated CSV string contains the correct number of fields, includes all required components (caseId, playerId, activity, value, score), and properly terminates with a newline character.

Common failures & recommended fixes:

* Inconsistent CSV formatting: Validate delimiter usage and escaping rules. If activity descriptions may contain commas, consider adopting a robust CSV utility to ensure reliable output.



# - **`src/test/java/com/jeopardy/question/QuestionTest.java`**
  - **Location**: `src/test/java/com/jeopardy/question/QuestionTest.java`
Purpose: Integration tests validating the full question-loading pipeline across all file formats (CSV, JSON, XML), the behaviour of the Question model, and the correct wiring of QuestionService.

Key methods exercised:
* Loader load(filename) methods, Question.evaluate(), QuestionService.setQuestions(...), and retrieval operations such as getQuestions(), getAnsweredQuestions(), and getUnansweredQuestions().

Important assertions:
* Each loader returns a non-empty ArrayList<Question> when provided with the sample files in assignment/data/; all Question fields (category, value, options, correctAnswer) are correctly populated; evaluate() matches answers case-insensitively; and QuestionService accurately categorizes answered vs. unanswered questions.

Fixtures/setup:
* Uses the sample dataset in assignment/data/ (sample_game_CSV.csv, sample_game_JSON.json, sample_game_XML.xml) to validate loader compatibility and parsing correctness.

Common failures & recommended fixes:

* File-not-found errors: Ensure tests are executed from the project root, or move fixtures into src/test/resources to enable classpath-based resolution.

* Parsing inconsistencies: Confirm that each loader’s parsing logic matches the structure of the sample files (e.g., JSON options array, XML element naming).

# - **`src/test/java/com/jeopardy/report/ReportGenerationTest.java`**
  - **Location**: `src/test/java/com/jeopardy/report/ReportGenerationTest.java`
Purpose: Integration tests for ReportGenerator across CSV, TXT, PDF, and DOCX formats.

Key methods exercised:

* ReportGenerator.update(ActivityLog)

* setFormat(...)

* createReport()

* clearData()

* Format-specific output behavior

Important assertions:

* reportGenerator.getActivityCount() matches the number of updates

* Clearing data removes entries

* Switching formats doesn’t lose existing data

* Dependencies:

* PDF generation: PDFBox

* DOCX generation: Apache POI
* These dependencies are defined in the pom.xml and may create files during tests.

Common failures & fixes:

* Missing native fonts / PDFBox issues: ensure required fonts exist or mock PDF creation

* Tests writing files: write to a temporary directory, assert file presence, then clean up




# **How to run tests**

From the project root (where `pom.xml` lives):

```powershell
cd .\assignment# 
mvn clean test
```

# Run a single test class:

```powershell
mvn -Dtest=com.jeopardy.question.QuestionTest test
```



