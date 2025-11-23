## Overview
The Multi-Player Jeopardy Game is implemented in Java 11 using Maven as the build tool. The application follows Object-Oriented Design principles and incorporates multiple design patterns to ensure maintainability, extensibility, and testability.

## How to run the application?

```javascript
npm start // or cd ./assignment && mvn exec:java -Dexec.mainClass='com.jeopardy.Client'
npm test // or cd ./assignment && mvn test
```

## Technology Stack

### Core Technologies
- **Language**: Java 11
- **Build Tool**: Maven 3.8.0+
- **Testing Framework**: JUnit 4.11
- **Version Control**: Git/GitHub

### Dependencies
| Dependency | Version | Purpose |
|-----------|---------|---------|
| junit | 4.11 | Unit testing framework |
| apache-pdfbox | 2.0.29 | PDF report generation |
| apache-poi (poi-ooxml) | 5.2.5 | DOCX (Word) document generation |

## Project Structure

```
jeopardy/
├── assignment/
│   ├── pom.xml                          # Maven configuration
│   ├── src/
│   │   ├── main/java/com/jeopardy/
│   │   │   ├── Client.java              # Client/UI interface
│   │   │   ├── command/                 # Command pattern implementation
│   │   │   │   ├── Command.java         # Command interface
│   │   │   │   ├── AnswerQuestionCommand.java
│   │   │   │   ├── SelectCategoryCommand.java
│   │   │   │   └── SelectQuestionCommand.java
│   │   │   ├── game/                    # Game engine and state
│   │   │   │   ├── GameEngine.java      # Main game controller
│   │   │   │   ├── GameState.java       # Current game state
│   │   │   │   ├── GameSettings.java    # Game configuration
│   │   │   │   └── Player.java          # Player model (Publisher)
│   │   │   ├── logging/                 # Activity logging
│   │   │   │   ├── ActivityLog.java     # Single activity record
│   │   │   │   ├── ActivityLogBuilder.java # Builder pattern
│   │   │   │   └── observer/            # Observer pattern
│   │   │   │       ├── Publisher.java   # Publisher interface
│   │   │   │       └── Subscriber.java  # Subscriber interface
│   │   │   ├── question/                # Question management
│   │   │   │   ├── Question.java        # Question model
│   │   │   │   ├── QuestionService.java # Question repository
│   │   │   │   └── loader/              # Strategy pattern for loading
│   │   │   │       ├── QuestionLoader.java
│   │   │   │       ├── CSVQuestionLoader.java
│   │   │   │       ├── JSONQuestionLoader.java
│   │   │   │       └── XMLQuestionLoader.java
│   │   │   ├── report/                  # Report generation
│   │   │   │   ├── ReportGenerator.java # Report collector (Subscriber)
│   │   │   │   └── format/              # Strategy pattern for formats
│   │   │   │       ├── ReportFormat.java    # Format interface
│   │   │   │       ├── CSVReportFormat.java
│   │   │   │       ├── TXTReportFormat.java
│   │   │   │       ├── PDFReportFormat.java
│   │   │   │       └── DOCXReportFormat.java
│   │   │   └── utils/
│   │   │       └── ActivityType.java    # Activity enumeration
│   │   └── test/java/com/jeopardy/
│   │       ├── command/commandTest.java
│   │       ├── game/GameIntegrationTest.java
│   │       ├── logging/
│   │       │   ├── ActivityLogTest.java
│   │       │   └── ActivityLogBuilderTest.java
│   │       ├── question/QuestionTest.java
│   │       └── report/ReportGenerationTest.java
│   ├── data/                            # Game content files
│   │   ├── sample_game_CSV.csv
│   │   ├── sample_game_JSON.json
│   │   └── sample_game_XML.xml
│   └── output/                          # Generated reports
│       ├── jeopardy_report_*.csv
│       ├── jeopardy_report_*.txt
│       ├── jeopardy_report_*.pdf
│       ├── jeopardy_report_*.docx
│       └── game_event_log.csv
├── pom.xml
├── README.md
└── [documentation]
```

## File Formats

### Input: Game Content Files

#### CSV Format (sample_game_CSV.csv)
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Science,100,What is the powerhouse of the cell?,Mitochondria,Nucleus,Ribosome,Endoplasmic Reticulum,A
History,200,What year did the Titanic sink?,1912,1915,1920,1905,A
```

**Columns:**
- `Category`: Question category (e.g., Science, History)
- `Value`: Point value (100, 200, 300, 400, 500)
- `Question`: Question text
- `OptionA-D`: Multiple choice options
- `CorrectAnswer`: Correct option (A, B, C, or D)

#### JSON Format (sample_game_JSON.json)
```json
[
    {
        "Category": "Science",
        "Value": 100,
        "Question": "What is the powerhouse of the cell?",
        "Options": {
            "A": "Mitochondria",
            "B": "Nucleus",
            "C": "Ribosome",
            "D": "Endoplasmic Reticulum"
        },
        "CorrectAnswer": "A"
    }
]
```

#### XML Format (sample_game_XML.xml)
```xml
<?xml version="1.0" encoding="utf-8"?>
<JeopardyQuestions>
    <QuestionItem>
        <Category>Science</Category>
        <Value>100</Value>
        <QuestionText>What is the powerhouse of the cell?</QuestionText>
        <Options>
            <OptionA>Mitochondria</OptionA>
            <OptionB>Nucleus</OptionB>
            <OptionC>Ribosome</OptionC>
            <OptionD>Endoplasmic Reticulum</OptionD>
        </Options>
        <CorrectAnswer>A</CorrectAnswer>
    </QuestionItem>
</JeopardyQuestions>
```

### Output: Report Files

#### CSV Report Format
```csv
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
game-001,Alice,SELECT_CATEGORY,2025-11-19T10:30:45.123Z,Science,200,A,Correct,200
game-001,Bob,SELECT_CATEGORY,2025-11-19T10:31:12.456Z,History,300,A,Correct,300
```

#### TXT Report Format
```
JEOPARDY PROGRAMMING GAME REPORT
================================

Case ID: game-001

Players: Alice, Bob

Gameplay Summary:
-----------------
Turn 1: Alice selected Science for 200 pts
Question: What is the powerhouse of the cell?
Answer: Mitochondria — Correct (+200 pts)
Score after turn: Alice = 200

Turn 2: Bob selected History for 300 pts
Question: What year did the Titanic sink?
Answer: 1912 — Correct (+300 pts)
Score after turn: Bob = 300

Final Scores:
Alice: 200
Bob: 300

Generated: 2025-11-19 10:35:00
```

#### PDF Report Format
- Professional 2-column layout
- Header with title and case ID
- Bulleted player list
- Detailed gameplay sections with proper line breaks and spacing
- Final scores table
- Footer with generation timestamp
- Automatic pagination for large games

#### DOCX Report Format
- Microsoft Word document (.docx)
- Same structure as PDF for consistency
- Editable paragraphs and sections
- Bold headers and formatting
- Compatible with Word, Google Docs, LibreOffice
- Professional appearance

#### Process Mining Log (game_event_log.csv)
```csv
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
game-001,system,START_GAME,2025-11-19T10:30:00.000Z,,,,0
game-001,system,LOAD_FILE,2025-11-19T10:30:05.000Z,,,,0
game-001,system,FILE_LOADED_SUCCESSFULLY,2025-11-19T10:30:06.000Z,,,,0
game-001,system,SELECT_PLAYER_COUNT,2025-11-19T10:30:10.000Z,,,,0
game-001,Alice,ENTER_PLAYER_NAME,2025-11-19T10:30:15.000Z,,,,0
game-001,Bob,ENTER_PLAYER_NAME,2025-11-19T10:30:20.000Z,,,,0
game-001,Alice,SELECT_CATEGORY,2025-11-19T10:30:45.000Z,Science,200,,0
game-001,Alice,SELECT_QUESTION,2025-11-19T10:30:50.000Z,Science,200,,0
game-001,Alice,ANSWER_QUESTION,2025-11-19T10:31:00.000Z,Science,200,A,Correct,200
game-001,Alice,SCORE_UPDATED,2025-11-19T10:31:01.000Z,,,,200
game-001,Bob,SELECT_CATEGORY,2025-11-19T10:31:12.000Z,History,300,,0
game-001,system,GENERATE_REPORT,2025-11-19T10:35:00.000Z,,,,0
game-001,system,GENERATE_EVENT_LOG,2025-11-19T10:35:01.000Z,,,,0
game-001,system,EXIT_GAME,2025-11-19T10:35:05.000Z,,,,0
```

**Activity Types:**
- `START_GAME` - Game initialization
- `LOAD_FILE` - File loading initiated
- `FILE_LOADED_SUCCESSFULLY` - File loaded
- `SELECT_PLAYER_COUNT` - Player count selected
- `ENTER_PLAYER_NAME` - Player name entered
- `SELECT_CATEGORY` - Category selected
- `SELECT_QUESTION` - Question value selected
- `ANSWER_QUESTION` - Answer submitted
- `SCORE_UPDATED` - Score changed
- `GENERATE_REPORT` - Report generation started
- `GENERATE_EVENT_LOG` - Event log generation
- `EXIT_GAME` - Game ended

## Building and Running

### Prerequisites
- Java 11 or higher
- Maven 3.8.0 or higher

### Build Instructions

#### Clean Compile
```bash
cd assignment
mvn clean compile
```

#### Package Application
```bash
mvn clean package
```

#### Run Tests
```bash
mvn test
```

#### Run Specific Test Class
```bash
mvn test -Dtest=ActivityLogTest
mvn test -Dtest=ReportGenerationTest
```

#### Run Application
```bash
mvn compile exec:java
```
OR for ubuntu OS
```bash
java -cp target\classes com.jeopardy.Client
```
### Maven Commands Reference

| Command | Purpose |
|---------|---------|
| `mvn clean` | Remove build artifacts |
| `mvn compile` | Compile source code |
| `mvn test` | Run all unit tests |
| `mvn install` | Install to local repository |


## Running Tests
```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=ActivityLogTest

# Run with coverage (requires plugin)
mvn test jacoco:report
```

## Output Directory Structure

```
output/
├── jeopardy_report_YYYYMMDD_HHMMSS.csv   # Spreadsheet export
├── jeopardy_report_YYYYMMDD_HHMMSS.txt   # Text summary
├── jeopardy_report_YYYYMMDD_HHMMSS.pdf   # Professional PDF
├── jeopardy_report_YYYYMMDD_HHMMSS.docx  # Word document
└── game_event_log.csv                     # Process mining log
```

**Filename Format:** `jeopardy_report_YYYYMMDD_HHMMSS.{format}`
- YYYYMMDD: Timestamp date (e.g., 20251119)
- HHMMSS: Timestamp time (e.g., 103045)
- format: csv, txt, pdf, or docx
