The basic rest api methods are implemented: GET, POST, PUT, PATCH, DELETE.
Methods for working with the user entity, tasks, subtasks have been implemented.

Примечание: ItemsTasksApi можно не использовать, для работы с задачами достаточно TasksApi, но тогда при редактировании конкретного item в массиве items нужно передавать весь массив целиком.

Все методы GET возвращают массив объектов.
Методы create, edit - возвращают объект аналогичный переданному в случае успеха, или текст с сообщением об ошибке.
Методы DELETE возвращают стандартный объект response

Некоторые методы в случае ошибки генерируют объект Error необходимо использовать перехват ошибок для избежания краха приложения, текст ошибки в error.message

Note: ItemsTasksApi can be omitted, TasksApi is enough to work with tasks, but then when editing a dream specific item in the items array, you need to transfer the entire array as a whole.

All GET methods return an array of objects.
Methods create, edit - return an object similar to the passed one in case of success, or a text with an error message.
DELETE methods return standard response object

Some methods generate an Error object in case of an error, you must use error interception to avoid crashing the application, the error text is in error.message

To use, import the module into a component
