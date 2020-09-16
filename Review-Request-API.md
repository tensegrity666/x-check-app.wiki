## by [DEnFUrt](https://github.com/DEnFUrt)

Модуль для работы с сущностью review request.
Во многом повторяет методы для сущности tasks.
Структура сущности review request в которую нужно передать в метод createRevReq параметром data.
   СТРУКТУРА объекта в параметре data:
 ```javascript
{
      id: "rev-req-", // префикс id желательно передавать это свойство
      crossCheckSessionId: null, // or id cross-check-session for example "rss2020Q3react-xcheck"по ТЗ может быть null если 
                                                 // создается не в рамках кросс-чек сессии
      author: githubId, // пользователь из свойства **user.githubId** Внимание! Обязательное поле!
      task: taskId, // id задачи из свойства **task.id**  Внимание! Обязательное поле!
      url_pr: 'https://github...', // ссылка на пулл реквест
      url_deploy: 'https://app...', // ссылка на деплой
      selfGrade: { // в этот объект передаются id пунктов задачи, самооценка и комментарий студента
        basic_p1: {score: 20, comment: "Well done!"},
        extra_p1: {score: 15, comment: "Some things are done, some are not"},
        fines_p1: {score: 0, comment: "No ticket today"},
      }
    }
```
Для того, чтобы сформировать свойство selfGrade нужно в форму создания запроса на ревью загрузить список пунктов из задачи на которую создают запрос ревью. Список пунктов хранится в свойстве **task.items**. 
Получить items можно использовав метод getTask(id) из модуля tasks-api.js, 
```javascript
taskApi.getTask(id).then((res) => {
     res.items);
```
или использовать метод getItemsTask(taskId) из модуля items-tasks-api.js
```javascript
    itemsTasksApi.getItemsTask(taskId)
      .then((items) => items);
  }
```
После того как пользователь проставит баллы самопроверки и прокомментирует свой решение, необходимо сформировать объект в свойстве selfGrade 
```javascript
 selfGrade: { 
        basic_p1: {score: 20, comment: "Well done!"},
        extra_p1: {score: 15, comment: "Some things are done, some are not"},
        fines_p1: {score: 0, comment: "No ticket today"},
      }
```
где // basic_p1 и тп. - id пунктов задачи (task) из свойства 
```javascript
items: [
      {
        **id: "task-item-kf5axky7"**
     ...}
```
`{score: 20, comment: "Well done!"} `-  самооценка и комментарий студента

При создании review request свойство статус записи - DRAFT 
`state: DRAFT,`
Предполагается, что записи в этом статусе видны только автору записи и пользователю с ролью **supervisor**
Для того, чтобы запрос ревью стал доступен другим пользователям его необходимо перевести в статус **PUBLISHED**
Для этого воспользуйтесь методом 
```javascript
revReqApi.toggleRevReqState({
    githubId,
    revReqId,
    requiredState 
  })
```
где **requiredState = 'DRAFT_TO_PUBLISHED'**

Права на создание, редактирование, удаление и перевод из DRAFT в PUBLISHED записи доступны пользователям с ролью **student**
Внимание пользователь может редактировать записи только созданные им самим.

