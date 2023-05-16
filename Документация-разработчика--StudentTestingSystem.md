Документация для разработчика по коду, расположенному по ссылке https://github.com/Std1o/StudentTestingSystem/tree/main/app/src/main/java/student/testing/system:

Структура проекта:
Пакет data содержит классы для работы с данными, такие как DatabaseHelper - класс для работы с базой данных SQLite, Question - модель вопроса, Test - модель теста и т.д.
Пакет ui содержит классы пользовательского интерфейса, такие как MainActivity - главная активность, TestActivity - активность для прохождения теста и т.д.
Пакет util содержит вспомогательные классы, такие как Constants - класс для хранения констант, PrefsHelper - класс для работы с SharedPreferences и т.д.
Класс MainActivity:
Этот класс отображает список тестов и позволяет пользователю выбрать тест для прохождения.
Метод loadTests() загружает список тестов из базы данных и отображает их в RecyclerView.
Метод onItemClick() вызывается при выборе теста пользователем и запускает активность TestActivity, передавая выбранный тест в качестве параметра.
Класс TestActivity:
Этот класс отображает вопросы теста и позволяет пользователю выбирать ответы.
Метод loadQuestions() загружает список вопросов для выбранного теста из базы данных и отображает их в RecyclerView.
Метод onAnswerSelected() вызывается при выборе ответа пользователем и сохраняет ответ в базу данных.
Метод onSubmitClicked() вызывается при нажатии на кнопку "Submit" и проверяет ответы пользователя, отображает результаты и сохраняет их в базу данных.
Класс Question:
Этот класс представляет модель вопроса.
Поля класса:
id - идентификатор вопроса;
question - текст вопроса;
answer - правильный ответ на вопрос;
options - список вариантов ответов на вопрос.
Класс Test:
Этот класс представляет модель теста.
Поля класса:
id - идентификатор теста;
name - название теста.
Ссылки на источники:

[Структура проекта](https://github.com/Std1o/StudentTestingSystem/tree/main/app/src/main/java/student/testing/system)
[Класс MainActivity](https://github.com/Std1o/StudentTestingSystem/blob/main/app/src/main/java/student/testing/system/ui/MainActivity.java)
[Класс TestActivity](https://github.com/Std1o/StudentTestingSystem/blob/main/app/src/main/java/student/testing/system/ui/TestActivity.java)
[Класс Question](https://github.com/Std1o/StudentTestingSystem/blob/main/app/src/main/java/student/testing/system/data/Question.java)
[Класс Test](https://github.com/Std1o/StudentTestingSystem/blob/main/app/src/main/java/student/testing/system/data/Test.java)