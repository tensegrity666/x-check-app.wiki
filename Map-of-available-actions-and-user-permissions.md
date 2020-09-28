Для работы с приложением необходимо назначить пользователям соответствующие роли.
Всего определены 4 роли:
1. `author` - создание, удаление, редактирование task. Создание, редактирование, удаление review. Спецоперации.
2. `student` - создание, удаление, редактирование review request. Создание, редактирование, удаление review. Спецоперации.
3. `supervisor`  - Создание, редактирование, удаление review. Создание, редактирование, удаление cross-check-session. Создание записи 
финального подсчета баллов cross-check-session запуск процедуры расчета и перерасчета баллов. Спецоперации. 
4. `systems` - системная учетная запись, для автоматизации действий. Создание записи финального подсчета баллов cross-check-session запуск процедуры расчета и перерасчета баллов. Спецоперации.  

В терминах приложения под спецоперациями понимается процедура изменения статуса записей, например DRAFT -> PUBLISHED 
Записи сущностей имеют определенный статус. Для каждого статуса определен набор доступных операций и список ролей пользователя которые имеют право на выполнение этих операций.      

1. ### Task

  **статус: DRAFT**

    действие: EDIT_TASK -  roles: author

    действие: DELETE_TASK - roles: author

    действие: DRAFT_TO_PUBLISHED - roles: author, supervisor

  **статус: PUBLISHED**

     действие: PUBLISHED_TO_DRAFT - roles: supervisor

     действие: PUBLISHED_TO_ARCHIVED - roles: supervisor

  **статус: ARCHIVED**

     действие: ARCHIVED_TO_PUBLISHED - roles: supervisor

 **статус CREATE**

     действие: CREATE_TASK - roles: author

_Примечание: редактировать и удалять task может только пользователь создавший этот task_
 
2. ### Review request

   **статус: DRAFT**

      `действие: EDIT_REVREQ -  roles: student`

      `действие: DELETE_REVREQ - roles: student`

      `действие: DRAFT_TO_PUBLISHED - roles: student `

   **статус: PUBLISHED**

      `действие: PUBLISHED_TO_DRAFT - roles: supervisor`

      `действие: PUBLISHED_TO_COMPLETED - roles: supervisor, systems`
   
   **статус: COMPLETED**   

      `действие: COMPLETED_TO_PUBLISHED - roles: supervisor  `

   **статус CREATE**

 `    действие: CREATE_REVREQ - roles: student`

_Примечание: редактировать и удалять review request может только пользователь создавший этот review request_

3. ### Cross-check-session     
     
   **статус: DRAFT**

`      действие: EDIT_CROSSCHECK -  roles: supervisor`

`      действие: DELETE_CROSSCHECK- roles: supervisor`

`      действие: DRAFT_TO_REQUESTS_GATHERING - roles: supervisor, systems`

   **статус: REQUESTS_GATHERING**

`      действие: EDIT_CROSSCHECK -  roles: supervisor, systems`

`      действие: REQUESTS_GATHERING_TO_CROSS_CHECK-  roles: supervisor, systems`

   **статус: CROSS_CHECK**
  
`      действие: CROSS_CHECK_TO_COMPLETED -  roles: supervisor, systems   `
     
   **статус: CROSS_CHECK**

`      действие: CREATE -  roles: supervisor, systems`
     
4. ### Reviews
 
    **статус: DRAFT**

`      действие: EDIT_REVIEW -  roles: supervisor, author, student`

`      действие: DELETE_REVIEW - roles: supervisor, author, student`

`      действие: DRAFT_TO_PUBLISHED- roles: supervisor, author, student`
 
   **статус: PUBLISHED**

      `действие: PUBLISHED_TO_DISPUTED -  roles: student`

      `действие: PUBLISHED_TO_ACCEPTED -  roles: supervisor, author, student, systems `

   **статус: DISPUTED**

     ` действие: EDIT_REVIEW -  roles: supervisor, author, student`

      `действие: DISPUTED_TO_ACCEPTED -  roles: supervisor, author, student, systems `

   **статус: ACCEPTED**

      `действие: ACCEPTED_TO_REJECTED -  roles: supervisor`

   **статус: REJECTED**

     ` действие: REJECTED_TO_ACCEPTED -  roles: supervisor `

      `действие: REJECTED_TO_DISPUTED -  roles: supervisor  `
     
   **статус: CREATE**

`      действие: CREATE_REVIEW -  roles: supervisor, author, student `
   
_Примечание: редактировать и удалять review в статусе DRAFT может только пользователь создавший этот review. Перевести review из статуса PUBLISHED в статус DISPUTED может только пользователь создавший review request на который было создано review. Редактировать в статусе DISPUTED могут пользователи авторы review и review request на который было создано review_  
      
4. ### Gradebook

Статусы записей не предусмотрены. Создание, удаление, редактирование (перерасчет) доступны пользователям с ролью supervisor, systems 
       
   
 