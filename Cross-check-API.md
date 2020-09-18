## by [DEnFUrt](https://github.com/DEnFUrt)

Модуль для работы с сущностью cross-check-session.
Во многом повторяет методы для сущности review request.
Структура сущности cross-check-session которую нужно передать в метод **createCCSession({ githubId, data })**, аргументы метода передаются объектом!
    СТРУКТУРА объекта в параметре data:
```
{
      id: "rss2020Q3react-xcheck",            // Обязательное поле! Задается пользователем при создании кросс-чек сессии, должно быть уникальным
      taskId: "simple-task-v1",                 // Обязательное поле! ID задачи на которую открывается кросс-чек сессия
      coefficient: 0.7,                               // Коэффициент оценки
      startDate: "2020-07-07",               // Начало кросс-чек сессии
      endDate: "2020-07-14",                // Окончание сессии
      discardMinScore: true,     
      discardMaxScore: false,    
      minReiewsAmount: 1,        
      desiredReviewersAmount: 2, 
      attendees: []                                  // Обязательное поле! При создании DRAFT cross-check-session передается пустой массив
    }
```

при вызове метода проводятся проверки на уникальность id сессии, на пустое поле id и taskId, роли пользователя 

После сформирования пар проверяющих необходимо передать свойство **attendees** в запись cross-check-session.
Для этого воспользуйтесь методом 
**editCCSession({ githubId, ccSessionId, data })** - метод редактирование cross-check-session, редактируются только те поля которые переданы в параметре data,  аргументы метода передаются объектом!
    Можно передавать в **data** только `attendees: [{...}, {...}]` после определения пар кросс-чека.
    Структура объекта в массиве attendees: [] 
 ```
{
        githubId: "ButterBrot777", // Обязательное поле!
        reviewerOf: [                      // Обязательное поле! Массив githubId студентов распределенных для проверки cross-check-session
          "torvalds",
          "cardamo"
        ]
      }
```
Метод **getCCSessionAttendees(ccSessionId)** - выводит значение свойства attendees записи cross-check-session, требуется передача в аргументе id сессии, возвращает полные данные в виде массива объектов.

При создании cross-check-session свойство статус записи - DRAFT (state: DRAFT).
Предполагается, что записи cross-check-session в этом статусе видны только пользователю с ролью supervisor
Для того, чтобы cross-check-session стала доступна другим пользователям её  необходимо перевести в статус REQUESTS_GATHERING. В этом статусе cross-check-session доступна для просмотра студентами. Студенты создают review request своих работ с указанием id cross-check-session и id task.
Следующий статус CROSS_CHECK - в этот статус необходимо переводить запись cross-check-session после создания пар проверяющих и передачи сформированного свойства **attendees** в соответствующую cross-check-session.
После завершения сессии cross-check-session переводится в статус COMPLETED.

Редактирование cross-check-session возможно в статусах DRAFT и  REQUESTS_GATHERING
Удаление cross-check-session возможно только в статусе DRAFT 

Для изменения статуса cross-check-session воспользуйтесь методом

```
toggleCCSessionState({
    githubId,
    ccSessionId,
    requiredState  
  }) - переключение статуса DRAFT, REQUESTS_GATHERING, CROSS_CHECK, COMPLETED,
```
Аргумент requiredState формализован и может принимать только перечисленные значения: 
**DRAFT_TO_REQUESTS_GATHERING, REQUESTS_GATHERING_TO_CROSS_CHECK, CROSS_CHECK_TO_COMPLETED**

Права на создание, редактирование, удаление и изменение статуса доступны пользователям с ролью supervisor и системной учетной записи с ролью "systems"
