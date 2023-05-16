Классы
User
Класс User представляет собой модель пользователя с полями id, name, email, password и role.

public class User {
    private int id;
    private String name;
    private String email;
    private String password;
    private String role;
    
    // Конструкторы, геттеры и сеттеры
}
Test
Класс Test представляет собой модель теста с полями id, name, description и questions.

public class Test {
    private int id;
    private String name;
    private String description;
    private List<Question> questions;
    
    // Конструкторы, геттеры и сеттеры
}
Question
Класс Question представляет собой модель вопроса с полями id, text и answers.

public class Question {
    private int id;
    private String text;
    private List<Answer> answers;
    
    // Конструкторы, геттеры и сеттеры
}
Answer
Класс Answer представляет собой модель ответа на вопрос с полями id, text и isCorrect.

public class Answer {
    private int id;
    private String text;
    private boolean isCorrect;
    
    // Конструкторы, геттеры и сеттеры
}
Result
Класс Result представляет собой модель результата теста с полями id, test, user, date и result.

public class Result {
    private int id;
    private Test test;
    private User user;
    private Date date;
    private int result;
    
    // Конструкторы, геттеры и сеттеры
}
