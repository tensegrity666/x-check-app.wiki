## by [DEnFUrt](https://github.com/DEnFUrt)

**Модуль cross-check-api.js для работы с сущностью cross-check-session**. Основные методы модуля не отличаются от аналогичных модулей API.

Специальные методы:

`getCCSessionAttendees(ccSessionId)` - выводит значение свойства attendees кросс-чек-сессии, требуется передача в аргументе id сессии, возвращает полные данные в виде массива объектов

`getCCSessionByStateNoDraft()` - возвращает сессии в статусе отличном от статуса DRAFT

`getCCSessionByStateDraft()` - возвращает сессии в статусе DRAFT
  
`createCCSession({ githubId, data })` - создание кросс-чек-сессии, аргументы метода передаются объектом!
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
   
`editCCSession({ githubId, ccSessionId, data })` - редактирование кросс-чек-сессии, редактируются только те поля которые переданы в data, аргументы метода передаются объектом!
Можно передавать attendees: [{...}, {...}] после определения пар кросс-чека.
Структура объекта в массива attendees: [] 
```
{
  githubId: "ButterBrot777", // Обязательное поле!
    reviewerOf: [               // Обязательное поле!
      "torvalds",
      "cardamo"
    ]
}
```
Метод
```
toggleCCSessionState({
    githubId,
    ccSessionId,
    requiredState  
  }) 
```
- переключение статуса DRAFT, REQUESTS_GATHERING, CROSS_CHECK, COMPLETED,
Аргумент requiredState формализован и можем принимать только перечисленные значения: **DRAFT_TO_REQUESTS_GATHERING, REQUESTS_GATHERING_TO_CROSS_CHECK, CROSS_CHECK_TO_COMPLETED** 

Последние 3 метода возвращают объект идентичный переданному в случае успеха, или сообщение об ошибке. Формат сообщения - объект вида {error: true, message: 'text ...'}

Экземпляры сущности cross-check-session могут находится в статусах DRAFT, REQUESTS_GATHERING, CROSS_CHECK, COMPLETED. В каждом статусе существует свой набор доступных действий пользователя для определенных ролей. При осуществлении манипуляций с набором данных проводятся проверки по матрице доступа:

**В статусе CREATE** - пользователь с ролью "supervisor" и "sytems" имеет право создавать cross-check-session 

**В статусе DRAFT:**

- EDIT_CROSSCHECK, DELETE_CROSSCHECK - пользователь с ролью "supervisor" имеет право редактировать, удалять сессии. 
- DRAFT_TO_REQUESTS_GATHERING - пользователь с ролью "supervisor" и "sytems" имеет право на изменение статуса в REQUESTS_GATHERING

**В статусе REQUESTS_GATHERING** доступно редактирование сессии, в том числе для записи массива attendees, а также перевод статуса в CROSS_CHECK для пользователей с ролью "supervisor" и "sytems".

**В статусе CROSS_CHECK** - пользователь с ролью "supervisor" и "sytems" имеет право на изменение статуса в COMPLETED

**Предполагаемый алгоритм приложения:**

1. Пользователь с ролью supervisor выбирает task, вводит уникальное имя кросс-чек-сессии, другие необходимые параметры и создает запись.
По умолчанию создается запись с статусом DRAFT. В этом статусе запись не доступна для просмотра студентами. При создании записи проводятся проверки на уникальность id, на существование task 
2. Пользователь supervisor переводит запись в статус REQUESTS_GATHERING. В этом статусе студенты создают review request своих работ с указанием id cross-check-session и id task.
3. После завершения этапа создания review request необходимо сформировать пары проверяющих и передать сформированное свойство **attendees** в соответствующую cross-check-session. 
4. Запись переводится в статус CROSS_CHECK - в этом статусе происходит процедура проверки работ и создание review студентами.
5. После завершения сессии и расчета финальной оценки cross-check-session переводится в статус COMPLETED.

