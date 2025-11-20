# **Test Files Summary**


- **`src/test/java/com/jeopardy/command/commandTest.java`**
  - **Location**: `src/test/java/com/jeopardy/command/commandTest.java`
  - **Purpose**: Unit-level tests for command objects and `Player` command execution.
  - **Key methods exercised**: `SelectQuestionCommand.execute()`, `AnswerQuestionCommand.execute()`, `Player.setCommand()`, `Player.doCommand()`.
  - **Important assertions**: Commands run without throwing exceptions; `Player` handles null commands safely; both correct and incorrect answers are exercised.
  - **Fixtures / setup**: Tests create `Player` objects and a `Question` using reflection to set private fields (`question`, `correctAnswer`, `options`).
  - **Common failures & fixes**:
    - NPE when `question` fields are null: ensure reflection setup matches `Question` private field names.
    - Command-side exceptions: inspect command logic and engine state initialization.


- **`src/test/java/com/jeopardy/game/GameIntegrationTest.java`**
  - **Location**: `src/test/java/com/jeopardy/game/GameIntegrationTest.java`
  - **Purpose**: Higher-level integration tests covering `GameEngine`, `GameState`, `GameSettings`, and player flows.
  - **Key scenarios**: selecting categories, selecting questions, answering questions, score aggregation, player list management and turn handling.
  - **Important assertions**: Aggregated score values, player counts, current player non-null, and successful execution of the end-to-end flow.
  - **Fixtures / setup**: Instantiates `GameEngine.Instance()`, `Player` objects and a test `Question` (set with reflection). Prints progress for debugging.
  - **Common failures & fixes**:
    - Flaky ordering or state retention between tests: reset shared singletons (e.g., `GameEngine`) between tests or run tests in isolated JVMs.
    - Score mismatches: verify `GameState.addScore()` logic and initialization.


- **`src/test/java/com/jeopardy/logging/ActivityLogBuilderTest.java`**
  - **Location**: `src/test/java/com/jeopardy/logging/ActivityLogBuilderTest.java`
  - **Purpose**: Unit tests that validate the `ActivityLogBuilder` fluent interface and correct `ActivityLog` construction.
  - **Key methods exercised**: builder setters (`setCaseId`, `setPlayerId`, `setActivity`, etc.), `setTimestamp()`, `createActivityLog()`, and `reset()`.
  - **Important assertions**: Built `ActivityLog` has expected field values; `timestamp` is recent; builder can be reset and reused.
  - **Common failures & fixes**:
    - Time-based assertions failing occasionally: allow a 1–2 second window around `Instant.now()` or avoid brittle timestamp checks.


- **`src/test/java/com/jeopardy/logging/ActivityLogTest.java`**
  - **Location**: `src/test/java/com/jeopardy/logging/ActivityLogTest.java`
  - **Purpose**: Unit tests for `ActivityLog` data container and CSV formatting behavior.
  - **Key methods exercised**: `toCSVString()` and direct field access used in assertions.
  - **Important assertions**: CSV contains expected number of fields, includes caseId/playerId/activity/value/score, and ends with a newline.
  - **Common failures & fixes**:
    - CSV formatting differences: check delimiter usage and escaping rules; if CSV content can contain commas, switch to a well-tested CSV formatter.


- **`src/test/java/com/jeopardy/question/QuestionTest.java`**
  - **Location**: `src/test/java/com/jeopardy/question/QuestionTest.java`
  - **Purpose**: Integration test that covers all loaders (CSV/JSON/XML), the `Question` model behavior, and `QuestionService` wiring.
  - **Key methods exercised**: each loader's `load(filename)`, `Question.evaluate()`, `QuestionService.setQuestions(loader, filename)`, `getQuestions()`, `getAnsweredQuestions()`, `getUnansweredQuestions()`.
  - **Important assertions**: Each loader returns a non-empty `ArrayList<Question>` when given the sample files in `assignment/data/`; `Question` fields (category, value, options, correctAnswer) are populated; `evaluate()` is case-insensitive; `QuestionService` correctly reports unanswered/answered lists.
  - **Fixtures / setup**: Uses the sample input files in `assignment/data/` (`sample_game_CSV.csv`, `sample_game_JSON.json`, `sample_game_XML.xml`).
  - **Common failures & fixes**:
    - File-not-found: ensure working directory is project root (`assignment` path resolution relies on running tests from project root). Prefer using `src/test/resources` for classpath-based fixtures.
    - Parsing mismatches: verify loader logic matches the sample file schema (e.g., JSON `Options` structure, XML tag names).


- **`src/test/java/com/jeopardy/report/ReportGenerationTest.java`**
  - **Location**: `src/test/java/com/jeopardy/report/ReportGenerationTest.java`
  - **Purpose**: Integration tests for `ReportGenerator` across CSV, TXT, PDF, and DOCX formats.
  - **Key methods exercised**: `ReportGenerator.update(ActivityLog)`, `setFormat(...)`, `createReport()`, `clearData()`, and format-specific output behavior.
  - **Important assertions**: `reportGenerator.getActivityCount()` matches number of updates; clearing data removes entries; switching formats doesn't lose data.
  - **Dependencies**: PDF generation uses PDFBox, DOCX uses Apache POI — these are present in `pom.xml` and may create files during tests.
  - **Common failures & fixes**:
    - Missing native fonts or PDFBox issues: ensure environment has required font resources or mock PDF creation.
    - Tests that write files: prefer writing to a temporary directory and asserting presence of files, then cleaning up.


**How to run tests**

From the project root (where `pom.xml` lives):

```powershell
cd .\assignment
mvn clean test
```

Run a single test class (JUnit 4):

```powershell
mvn -Dtest=com.jeopardy.question.QuestionTest test
```

Run a single test method (JUnit 4):

```powershell
mvn -Dtest=com.jeopardy.question.QuestionTest#loadersAndServiceIntegration test
```


**Suggested next steps / improvements**

- Split large integration tests into smaller unit tests for faster, clearer failures.
- Add test fixtures to `src/test/resources/` and load them via the classpath for hermetic tests.
- Use a robust CSV parser (OpenCSV) to handle quoted fields and commas in text.
- Prefer loader methods that throw parsing exceptions rather than swallowing them; assert exception paths in tests.
- For tests that generate files, write to a temporary directory with `Files.createTempDirectory()` and assert file output there, then delete the temp directory.

If you want, I can run the test suite and fix any failures that appear. 


