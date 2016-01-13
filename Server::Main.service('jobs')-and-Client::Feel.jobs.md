## Server::Main.service('jobs')

###**Jobs::listen(job_type,foo) | foo(data...)**

На сервере доступен функционал задач для взаимодействия между сервисами, которые находятся в разных процессах.

Один из сервисов может сказать, что он выполняет такой-то тип задач с помощью такой-то функции:

```coffeescript
@jobsSendMail = (to,message)->
  console.log "sending mail to #{to} with message #{message} here"
  # ...
  return 'success'
....
@jobs = yield Main.service 'jobs'          # Получаем объект jobs для работы с задачами
yield @jobs.listen 'sendMail',@jobSendMail # Говорим, что задачи типа sendMail умеет решать функция @jobSendMail
```

###**Jobs::solve(job_type,data...)**

А другой сервис может поставить задачу на выполнение и получит результат

```coffeescript
@jobs = yield Main.service 'jobs'          # Получаем объект jobs для работы с задачами
# ставим задачу на выполнение с помощью функции @jobs.solve которая возвращает promise
# с помощью yield ждем результат работы из promise
result = yield @jobs.solve 'sendMail','putin@kremlin.ru','Привет Володька' 
console.log result # success
```

Один тип задач может слушать сразу несколько сервисов, тогда они будут выполнятся параллельно.

Кто первый успеет взять задачу тот и будет ее выполнять.

###**Exceptions**

Так же если во время выполнения задачи будут исключения, то они пробросятся до конечного ожидания работы функции.

```coffeescript
try
  ret = yield @jobs.solve 'hardJob',bigdata
  console.log ret # if success
catch err
  console.error err # if some error
```

###**Jobs::client(job_type,foo) | foo(user,data...)**

Так же можно слушать задачи которые приходят с браузера пользователя

```coffeescript
@jobGetTutor = (user,tutorIndex)->
  throw new Error 'you are not admin' unless user.admin
  return @tutors[tutorIndex]
....

yield @jobs.client 'getTutor',@jobGetTutor
```
Тогда поставленные на клиенте задачи будут перенаправлятся на сервер, решаться на сервере и результат работы отправляться обратно на клиент.

Проверка авторизации пользователя должна производиться в обязательном порядке с помощью объекта user, который приходит первым параметром в callback (@jobGetTutor(user,tutorIndex)).

Пример объекта user: 
```javascript
{ id: 'c541f0e47ef118950e74e412758ca359931b5265',
  registered: true,
  login: '9267952303',
  index: 112,
  type: { other: false, tutor: true, admin: true },
  other: false,
  tutor: true,
  admin: true }
```


## Client::Feel.jobs

###**Feel.jobs.listen(job_type,foo)**
###**Feel.jobs.solve(job_type,data...)**

На клиенте эти функции работают аналогично как и на сервере. Они созданы для удобства общения между модулями.

###**Feel.jobs.server(job_type,data...)**

С помощью этой фунции задача посылается для выполнения на сервер, в остальном по способу использования аналогична Feel.jobs.solve()

Задачи поставленные с помощью этой фунции выполняются только на сервере только с помощью функций поставленных с помощью метода Main.service('jobs')::client() которая описана выше.
