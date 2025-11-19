# Design Patterns
Patterns Used: Command, Observer, Builder, Strategy
## How were they used??

## Strategy
This is a behavioral design pattern was used to give options for loading questions. The context is the QuestionService, there is a central QuestionLoader interface, as well as 3 concrete classes: CSVQuestionLoader, JSONQuestionLoader, XMLQuestionLoader.
### Justification
This pattern allows you to define a family of behaviors, put each of them in a separate class, and make them interchangeable at runtime. This is important for the cases where you need behavior change without code.



## Command
This is a behavioral design pattern that was used to handle command management. There is a central Command interface, with 3 concrete classes: SelectQuestionCommand, SelectCategoryCommand, AnswerQuestionCommand. The controller, in this case is the game engine.
### Justification
This pattern encapsulates a request as an object, decoupling the sender from the receiver, it allows requests to be queued, logged, parameterized, or undone/redone. The ability to do these things proved to be useful for saving game states and report generation.


