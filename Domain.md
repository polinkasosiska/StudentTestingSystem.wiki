# Класс Question
# Класс "Question" представляет собой модель данных для вопросов теста. Он содержит следующие поля:

### `id - уникальный идентификатор вопроса`
### `text - текст вопроса`
### `options - список вариантов ответов`
### `correctOption - индекс правильного ответа в списке вариантов`
### `Также в классе "Question" определены геттеры и сеттеры для каждого поля.`

`public class Question {`
    `private String id;`
    `private String text;`
    `private List<String> options;`
    `private int correctOption;`
    
    `// конструкторы, геттеры и сеттеры`
`}`
##  Пример описания класса-контроллера "QuestionController":

##  Класс QuestionController
##  Класс "QuestionController" отвечает за обработку запросов, связанных с вопросами теста. Он содержит следующие методы:

### ``getAllQuestions() ``- возвращает список всех вопросов теста
### ``getQuestionById(String id)`` - возвращает вопрос с заданным идентификатором
### ``addQuestion(Question question) ``- добавляет новый вопрос в базу данных
### ``updateQuestion(String id, Question question)`` - обновляет информацию о вопросе с заданным идентификатором
### ``deleteQuestion(String id)`` - удаляет вопрос с заданным идентификатором
``
@RestController
@RequestMapping("/questions")
public class QuestionController {
    
    @Autowired
    private QuestionService questionService;
    
    @GetMapping
    public List<Question> getAllQuestions() {
        return questionService.getAllQuestions();
    }
    
    @GetMapping("/{id}")
    public Question getQuestionById(@PathVariable String id) {
        return questionService.getQuestionById(id);
    }
    
    @PostMapping
    public Question addQuestion(@RequestBody Question question) {
        return questionService.addQuestion(question);
    }
    
    @PutMapping("/{id}")
    public Question updateQuestion(@PathVariable String id, @RequestBody Question question) {
        return questionService.updateQuestion(id, question);
    }
    
    @DeleteMapping("/{id}")
    public void deleteQuestion(@PathVariable String id) {
        questionService.deleteQuestion(id);
    }
}
``