# Диаграмма последовательности: Аутентификация пользователя

## Описание

Данная диаграмма последовательности описывает процесс аутентификации пользователя в системе. Диаграмма показывает взаимодействие между пользователем, интерфейсом аутентификации, контроллером, сервисом аутентификации, базой данных и объектом сессии.

Процесс начинается с того, что **пользователь** инициирует вход в систему. **Интерфейс аутентификации** отображает форму для ввода логина и пароля. После ввода учётных данных они передаются в **контроллер**, который делегирует проверку **сервису аутентификации**.

**Сервис аутентификации** обращается к **базе данных** для поиска пользователя по логину. Если пользователь найден, выполняется проверка пароля. В случае успешной аутентификации создаётся **сессия** пользователя, и пользователь перенаправляется на главную страницу. При ошибке аутентификации выводится соответствующее сообщение.

---

## Участники диаграммы

| Участник | Описание |
|----------|---------|
| **User** | Актор, инициирующий процесс входа в систему |
| **AuthUI** | Интерфейсный компонент, отвечающий за отображение формы входа и взаимодействие с пользователем |
| **AuthController** | Контроллер, принимающий запрос на аутентификацию и управляющий потоком выполнения |
| **AuthService** | Сервисный слой, реализующий бизнес-логику аутентификации |
| **Database** | Компонент базы данных для поиска и проверки учётных записей пользователей |
| **Session** | Объект, представляющий пользовательскую сессию после успешного входа |

---

## Последовательность действий

### Основной поток (успешная аутентификация)

1. **User** вызывает метод `login()` у **AuthUI**
2. **AuthUI** отображает форму входа с помощью `showLoginForm()`
3. **User** вводит логин и пароль через `enterCredentials(login, password)`
4. **AuthUI** передаёт учётные данные в **AuthController** через `validateUser(login, password)`
5. **AuthController** вызывает **AuthService** с методом `authenticate(login, password)`
6. **AuthService** выполняет поиск пользователя в **Database** через `findUser(login)`
   - Если пользователь найден, **Database** возвращает объект пользователя
   - Если не найден, возвращается `null`
7. **AuthService** выполняет проверку пароля с помощью `verifyPassword(password, user.hash)`
8. При успешной проверке **AuthService** создаёт сессию через `createSession(user)`
9. **Session** возвращает идентификатор сессии `sessionId`
10. **AuthService** возвращает `success` в **AuthController**
11. **AuthController** передаёт результат `authResult(success)` в **AuthUI**
12. **AuthUI** отображает главное меню пользователю через `showMainMenu()`

### Альтернативный поток (ошибка аутентификации)

1. Если пользователь не найден или пароль неверен, **AuthService** возвращает `error`
2. **AuthController** передаёт `authResult(error)` в **AuthUI**
3. **AuthUI** отображает сообщение об ошибке через `showError()`
4. **User** может повторить попытку входа с помощью `retry()`

---

## Диаграмма

<img width="1413" height="1213" alt="sequence_diagram1 (1)" src="https://github.com/user-attachments/assets/74029e2b-4097-48be-8d31-b17611cd4ec2" />

---

# Диаграмма последовательности: CRUD операции над клиентом

## Описание

Данная диаграмма последовательности описывает выполнение CRUD операций (Create, Read, Update, Delete) над основной сущностью — клиентом (`Customer`). Диаграмма показывает взаимодействие между пользователем, контроллером, сервисом, репозиторием и базой данных для каждого типа операции.

Процесс начинается с выбора пользователем операции над клиентом. В зависимости от выбранной операции (создание, чтение всех записей, чтение по идентификатору, обновление или удаление) выполняется соответствующий набор взаимодействий между компонентами системы.

---

## Участники диаграммы

| Участник | Описание |
|----------|---------|
| **User** | Актор, инициирующий операции над клиентами |
| **CustomerController** | Контроллер, принимающий запросы и управляющий потоком выполнения CRUD операций |
| **CustomerService** | Сервисный слой, реализующий бизнес-логику работы с клиентами |
| **CustomerRepository** | Репозиторий для доступа к данным клиентов в базе данных |
| **Database** | Компонент базы данных, выполняющий SQL-запросы |

---

## Последовательность действий по операциям

### 1. CREATE — Создание клиента

1. **User** вызывает `createCustomer(data)` у **CustomerController**
2. **CustomerController** передаёт данные в **CustomerService** через `addCustomer(data)`
3. **CustomerService** выполняет валидацию данных с помощью `validate(data)`
4. **CustomerService** вызывает **CustomerRepository** через `insertCustomer()`
5. **CustomerRepository** выполняет SQL-запрос INSERT в **Database** через `executeQuery(INSERT)`
6. **Database** возвращает сгенерированный идентификатор
7. **CustomerRepository** возвращает созданного клиента `customerView()` в **CustomerService**
8. **CustomerService** возвращает успешный результат в **CustomerController**
9. **CustomerController** отображает пользователю сообщение `showMessage("Customer added")`

---

### 2. READ ALL — Получение всех клиентов

1. **User** вызывает `getAllCustomer()` у **CustomerController**
2. **CustomerController** передаёт запрос в **CustomerService** через `findAll()`
3. **CustomerService** вызывает **CustomerRepository** через `findAll()`
4. **CustomerRepository** выполняет SQL-запрос SELECT в **Database** через `executeQuery(SELECT)`
5. **Database** возвращает список клиентов
6. **CustomerRepository** возвращает список `customerViewList()` в **CustomerService**
7. **CustomerService** возвращает список в **CustomerController**
8. **CustomerController** отображает пользователю список клиентов через `displayCustomerList()`

---

### 3. READ BY ID — Получение клиента по идентификатору

1. **User** вызывает `getCustomerById(id)` у **CustomerController**
2. **CustomerController** передаёт запрос в **CustomerService** через `findById(id)`
3. **CustomerService** вызывает **CustomerRepository** через `findById(id)`
4. **CustomerRepository** выполняет SQL-запрос с условием WHERE id в **Database** через `executeQuery(WHERE id)`
5. **Database** возвращает данные клиента
6. **CustomerRepository** возвращает клиента `customerViewById()` в **CustomerService**
7. **CustomerService** возвращает клиента в **CustomerController**
8. **CustomerController** отображает пользователю данные клиента через `displayCustomer(data)`

---

### 4. UPDATE — Обновление данных клиента

1. **User** вызывает `updateCustomer(data)` у **CustomerController**
2. **CustomerController** передаёт данные в **CustomerService** через `updateCustomer()`
3. **CustomerService** вызывает **CustomerRepository** через `updateCustomer()`
4. **CustomerRepository** выполняет SQL-запрос UPDATE в **Database** через `executeQuery(UPDATE)`
5. **Database** возвращает количество затронутых строк
6. **CustomerRepository** возвращает успешный результат в **CustomerService**
7. **CustomerService** возвращает успешный результат в **CustomerController**
8. **CustomerController** отображает пользователю сообщение `showMessage("Customer updated")`

---

### 5. DELETE — Удаление клиента

1. **User** вызывает `deleteCustomer(id)` у **CustomerController**
2. **CustomerController** передаёт запрос в **CustomerService** через `deleteCustomer()`
3. **CustomerService** вызывает **CustomerRepository** через `deleteCustomer()`
4. **CustomerRepository** выполняет SQL-запрос DELETE в **Database** через `executeQuery(DELETE)`
5. **Database** возвращает количество затронутых строк
6. **CustomerRepository** возвращает успешный результат в **CustomerService**
7. **CustomerService** возвращает успешный результат в **CustomerController**
8. **CustomerController** отображает пользователю сообщение `showMessage("Customer deleted")`

---

## Диаграмма

<img width="1190" height="2873" alt="sequence_diagram2 (1)" src="https://github.com/user-attachments/assets/bc72b919-d434-4a54-92ff-c4b4330f2c7c" />


---

## Примечание

В представленных диаграммах визуально отображены пять основных CRUD операций. Каждая операция имеет свой уникальный цветовой блок на диаграмме, что позволяет легко различать различные сценарии использования. Взаимодействие между компонентами построено по принципу многоуровневой архитектуры, где контроллер делегирует операции сервису, сервис — репозиторию, а репозиторий взаимодействует с базой данных.