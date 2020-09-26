## by [DEnFUrt](https://github.com/DEnFUrt)
Модуль `gradebook-api.js` для работы с сущностью **Gradebook**. Основные методы модуля не отличаются от аналогичных модулей API.

Специальные методы:

`createGradebook({githubId, ccSessionId = null})` -создание журнала оценок, аргументы метода передаются объектом!
    Метод производит вычисления финальных оценок и создает запись в базе данных.

СТРУКТУРА объекта:
```
  {
    "id": "gradebook-...",
    "ccsId": "crossCheckTest", // ссылка на cross-check-session
    "authorOfCalc": "admin",   // пользователь создавший журнал
    "authorOfRecalc": null,    // последний пользователь производивший перерасчет
    "dataOfCalc": "26.09.2020", // дата создания журнала
    "dateOfRecalc": null,       // дата последнего перерасчета
    "scoreOf": [                // массив оценок работ
      {`
        "requestId": "rev-req-...",  // ссылка на review request
        "reguestAuthor": "student",`
        "acceptedRevCount": 1,      // количество review принятых к зачету
        "finalRating": 32,          // финальная оценка
        "reviews": [                // ссылки на review созданные по review request, для контроля
          {
            "reviewAuthor": "student 3",
            "reviewId": "rev-id-...",
            "reviewGrade": 35,       // сумма баллов по review
            "reviewState": "PUBLISHED"
          },
          {
            "reviewAuthor": "student 2",
            "reviewId": "rev-id-...",
            "reviewGrade": 35,
            "reviewState": "ACCEPTED"
          },
          {
            "reviewAuthor": "student 4",
            "reviewId": "rev-id-...",
            "reviewGrade": 15,
            "reviewState": "ACCEPTED"
          }
        ],
        "comment": ""                       // комментарии с пояснениями расчета
      },
      {...}
    ]
  }
```
`editGradebook({githubId, gradebookId = null})` - перерасчет оценок, вносит изменения в журнал, аргументы метода передаются объектом!
Изменяются свойства: 
```
{
  "authorOfRecalc": null,    // последний пользователь производивший перерасчет
  "dateOfRecalc": null,       // дата последнего перерасчета
  "scoreOf": [{...}, {...}]   // массив оценок работ
}
```

**Описание алгоритма расчета**

1. Произвести расчет оценок и создать запись в журнал оценок может пользователь с ролью supervisor и systems
При создании журнала проверяется уникальность id журнала, а так же на уникальность id cross-check-session. На одну сессию можно создать один журнал оценок.

2. Производится отбор review request со статусом PUBLISHED созданных в ходе cross-check-session и review связанных с id review request.

3. Отбрасываются review в статусах DRAFT и REJECTED.

4. В review со статусами PUBLISHED и ACCEPTED производится суммирование баллов из свойств score объектов массива grade

5. В review со статусом DISPUTED производится суммирование баллов из свойств suggestedScore объектов массива grade (такой алгоритм подсчета выбран для соблюдения принципа: любые сомнения трактуются в пользу студента)

6. Производится получение и проверка условий расчета указанных в cross-check-session (свойства coefficient, discardMinScore, discardMaxScore, minReiewsAmount)

6.1. review request у которых количество review меньше параметра minReiewsAmount получают 0 баллов, в свойство comment записывается соответствующий комментарий.

6.2. Если количество review больше minReiewsAmount, производится проверка на применимость параметров discardMinScore, discardMaxScore.
Если количество reviews меньше разницы между суммой положительных параметров discardMinScore, discardMaxScore и minReiewsAmount, эти параметры не применяются, так в противном случае возможны ситуации когда будут отброшены все review или их количество будет недостаточно для расчета. В свойство comment записывается соответствующий комментарий. Расчет производится согласно п.7 

6.3. Если параметры применяются, то, в зависимости от состояния discardMinScore, discardMaxScore отбрасываются одно review содержащее минимальное количество баллов и (или) одно review содержащее максимальное количество баллов соответственно.

7. Полученный в результате предыдущих манипуляций массив review передается для расчета среднего арифметического, результат умножается на coefficient и округляется до ближайшего целого.

8. Результаты расчета записываются в объект массива scoreOf.

При необходимости можно произвести перерасчет оценок вызовом метода `editGradebook`. Алгоритм расчета тот же. 
         
 
