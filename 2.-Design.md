# **Design Patterns**
Patterns Used: Command, Observer, Builder, Strategy


## _Strategy_
### Usage
This is a behavioral design pattern that was used to give options for loading questions. There are 2 places where it is used.

The first one occurs using `QuestionService` as its context, there is a central `QuestionLoader` interface, as well as 3 concrete classes: `CSVQuestionLoader`, `JSONQuestionLoader`, `XMLQuestionLoader`.

The second occurs when the context is `ReportGenerator`, there is a central `ReportFormat` interface, and 4 concrete classes: `PDFReportFormat`, `TXTReportFormat`, `CSVReportFormat`, `DOCXReportFormat`.

### Justification
This pattern enables you to define a family of behaviors, place each one in a separate class, and make them interchangeable at runtime. This is particularly important for cases where you need to implement behavior change without requiring code modification.


## _Command_
### Usage
This is a behavioral design pattern that was used to handle command management. There is a central `Command` interface, with 3 concrete classes: `SelectQuestionCommand`, `SelectCategoryCommand`, `AnswerQuestionCommand`. The controller, in this case, is the `GameController` interface, implemented by `GameEngine`.

### Justification
This pattern encapsulates a request as an object, decoupling the sender from the receiver. It allows requests to be queued, logged, parameterized, or undone/redone. The ability to do these things proved to be useful for saving game states and report generation.


## _Observer_
### Usage
This is also a behavioral pattern that establishes a one-to-many dependency between objects. In the context of the Jeopardy application, there are set `Subscriber` and `Publisher` interfaces.

The `Publisher` interface is implemented by:
- `GameEngine` - publishes game events (start, file load, game over)
- `ActivityPublisher` - a dedicated class that handles subscriber management and notification logic
- `Player` - publishes player-specific events (entering player name)

The `Subscriber` interface is implemented by `ReportGenerator`, which collects all activity logs for report generation.

### Justification
The observer pattern is used such that when a subject changes state, all observers/subscribers are notified. At this level, this is ideal to monitor and keep track of all activity, where the majority of it takes place, in the game engine. The ability to broadcast the `GameEngine` activity without tight coupling makes it easier to develop the `GameEngine`, as well as any component that is a publisher, by itself.


## _Builder Pattern_
### Usage
This is a creational design pattern that provides a step-by-step approach to constructing complex objects. The builder pattern was used to build activity logs. It uses an `ActivityLogBuilder` class to build `ActivityLog` objects, which uses the `ActivityType` enumeration. The `ActivityLogBuilder` has a composition relationship to the `GameEngine` as the game engine is comprised of Activities.

### Justification
This allows for a controlled and readable creation of ActivityLog objects and allows for optional fields without multiple constructors.


# **SOLID Principles**

## _Single Responsibility Principle_
### Description
A class should have one and only one reason to change: A change in responsibility.

### How was it implemented?
All classes perform a singular responsibility. There are command classes for each command, report formatting, game functionality aspects are separated, and activity logging is separate from gameplay.

#### Separation
The command functions are: `SelectQuestionCommand`, `SelectCategoryCommand`, `AnswerQuestionCommand`. Those are the 3 commands available to the game.

The dedicated report formatting classes are: `PDFReportFormat`, `DOCXReportFormat`, `TXTReportFormat`, and `CSVReportFormat`.

There are game functionality separations such as: `GameState`, `GameEngine`, `GameController`.

**`ActivityPublisher`** was extracted from `GameEngine` to handle Observer pattern management separately. This class focuses solely on:
- Managing subscribers (observers)
- Notifying subscribers of activity log events
- Maintaining the current activity log state

This separation ensures `GameEngine` focuses on game flow control while `ActivityPublisher` handles event broadcasting, reducing the responsibilities of `GameEngine` and improving maintainability.

The activity logging is also separate from gameplay, such that `ActivityLogBuilder` and the Activity classes exist outside and are logged through observers.


## _Open/Closed Principle_
### Description
Classes should be open for extension but closed for modification.

### How is it Implemented?
The strategy pattern and command pattern, as stated above, also very clearly use the open-closed principle.

`ReportGenerator` allows for the implementation of new report formats without changing any other report class files.

`Command` also allows the implementation of new commands without changing any other command file classes.

Observer is used so the `GameEngine` can allow for new subscribers without modifying existing game logic. The `ActivityPublisher` class implements the `Publisher` interface, enabling extension through new subscriber types without modifying existing code.

`QuestionLoader` follows the same strategy pattern, which allows for the implementation of new strategies for loading questions that don't affect other classes.

**`GameController`** interface allows the game control contract to be extended or reimplemented without modifying existing command classes that depend on it.


## _Liskov's Substitution Principle_
### Description
Objects of a superclass/interface should be replaceable with objects of its subclasses.

### How is it implemented?
`ReportFormat` Implementation - `ReportGenerator` can use any report format because all formats conform to the `ReportFormat` interface.

`Command` Interface - Player can execute any command implementation without checking its type.

**`GameController` Interface** - Commands (such as `AnswerQuestionCommand`, `SelectCategoryCommand`, `SelectQuestionCommand`) depend on the `GameController` interface rather than the concrete `GameEngine` implementation. This means any class implementing `GameController` can be substituted without affecting the commands. The interface defines core operations: `getState()`, `selectCategory()`, `selectQuestion()`, `updateCurrentPlayerScore()`, `setCurrentActivityLog()`, and `notifySubscribers()`.

**`Publisher` Interface** - Both `GameEngine` and `ActivityPublisher` implement the `Publisher` interface. Any component expecting a `Publisher` can work with either implementation, demonstrating substitutability.

`Subscriber` Implementations - `GameEngine` can notify any subscriber. Those include a player, the `ReportGenerator` class, or future UI implementations.

`QuestionLoader` - Subclasses all behave consistently and can be substituted freely.


## _Interface Segregation Principle_
### Description
Clients should not depend on interfaces they do not use.

### Implementation
Many focused interfaces are used throughout the project. These include:

1. `Command` Interface - only has the function declaration of `execute()`
2. `Subscriber` Interface - has only `update(ActivityLog)` function declaration
3. `Publisher` Interface - has only `subscribe()`/`unsubscribe()`/`notifySubscribers()` function declarations
4. `ReportFormat` Interface - has only `generate(List<ActivityLog>)`

**`GameController` Interface** - A focused interface that exposes only the methods needed by Command implementations:
- `getState()` - Access game state
- `selectCategory()` - Handle category selection
- `selectQuestion()` - Handle question selection
- `updateCurrentPlayerScore(int)` - Modify player scores
- `setCurrentActivityLog(ActivityLog)` - Set activity for logging
- `notifySubscribers()` - Trigger observer notifications

This interface ensures Command classes only depend on the game control operations they actually use, rather than all of `GameEngine`'s methods (like `start()`, `update()`, `onGameOver()`, etc.).

Separate Loaders also exist for the `QuestionLoader` interface, which only has the `load(String filename): ArrayList<Question>` function declaration. These have concrete CSV/XML/JSON file loader classes that implement it.


## _Dependency Inversion Principle_
### Description
Depend on abstractions, not concrete implementations.

### How was it implemented?
Implemented using the same patterns mentioned before, those being Command, Observer, and Strategy. All of these patterns use abstractions as dependencies instead of concrete implementations.

**`GameController` Interface** - This is a key example of DIP in action. The Command classes (`AnswerQuestionCommand`, `SelectCategoryCommand`, `SelectQuestionCommand`) depend on the `GameController` abstraction rather than the concrete `GameEngine` class:

```java
public class AnswerQuestionCommand implements Command {
    private final GameController controller;  // Depends on abstraction
    
    public AnswerQuestionCommand(GameController controller, String choice) {
        this.controller = controller;  // Injected at construction
        // ...
    }
}