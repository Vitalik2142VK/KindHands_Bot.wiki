#  Services
## `ChoosingAction`

___Описание___: Переопределяет полученные данные в требуемый класс или метод.

___Зависимости___: KindHandsBot, VolunteerRepository, UserRepository, ReportAnimalRepository, ReportAnimalPhotoRepository, TamedAnimalRepository

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
| textCommands() | Метод для обработки, введенного пользователем, текста или текстовых команд.
 boolean| boolean checkUser(Update update)   | Метод для проверки пользователя на блокировку.
| buttonCommands() | Метод для обработки, выбранной пользователем, кнопки.
|menuShelterHandler(String) | Метод обработки кнопок "меню приюта".
|menuAssistShelterHandler(String) | Метод обратки кнопок меню "Помощь приюту".
|menuShelterInfoHandler(String) | Метод обработки кнопок меню "Узнать информацию о приюте".
|menuHowGetAnimalFromShelterHandler(String) | Метод обработки кнопок меню "Как взять животное из приюта".
| checkBotState()| Метод проверяет статус пользователя к боту.
String| errorMessage(), errorMessage(String), errorEditMessage(String)|Методы отправляет сообщение пользователю в случае возникновения ошибки.



## `VolunteerService`

___Описание___: Работа с базой данных волонтеров. Принимает желающий стать волонтерами, а так же удаляет из БД. Отправляет уведомление волонтерам.

___Зависимости___: VolunteerRepository, UserRepository

___Используемые БД___: Volunteer,  User

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String |   | Отправляет строку пользователю, о том что идет поиск волонтера
String |   | Отправляет строку пользователю, о том что волонтер найден
String | addVolunteer(Update, String phone) | Сохраняет пользователя в БД Volunteer и отправляет строку, о том что волонтер принят
String | deleteVolunteer(Update) | Удаляет волонтера из БД Volunteer и отправляет строку, о том что волонтер удален
List<SendMessage> | getAdoptedVolunteers |  
(Update) | Находит список свободных волонтеров и конвертирует в SendMessage с сообщением о том что пользователю нужна помощь |  
String | addUserBlacklist(Long id, String messageBlock) | Добавляет пользователя в черный список, с указанной причиной
String | addUserAnimal(Long id, Long idAnimal) | Добавляет пользователю, взятое им, животное.
String | extendProbationPeriod(Long id, Integer term) | Продлевает испытательный срок пользователю.

## `AnimalService`
___Описание:___ Работа с базой данных животных. Волонтер добавляет животное, а так же удаляет из БД.

___Зависимости:___

___Используемые БД:___

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
Collection| getAllAnimals() | Возвращает список всех животных
String | addAnimal(Animal animal)| Добавляет в БД новое животное
String | changeStatusAnimal(Long id) | Меняет статус животного
String | removeAnimal(Long id) | Удаляет животное из БД

## `UserService`
___Описание:___ Работа с базой данных волонтеров. Принимает желающий стать волонтерами, а так же удаляет из БД. Отправляет уведомление волонтерам.

___Зависимости:___ UserRepository

___Используемые БД:___ 
[User](https://www.notion.so/Users-e7e464885467446eb6dd19b9e52b3127?pvs=21&gt)

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String | addUserBlacklist(Long id, String messageBlock) | Добавляет пользователя в черный список, с указанной причиной
String | addUserAnimal(Long id, Long idAnimal) | Добавляет пользователю, взятое им, животное.
String | extendProbationPeriod(Long id, Integer term) | Продлевает испытательный срок пользователю.

# KindHandsBot
___Описание:___ Основной класс для работы бота. Здесь описываются только методы, которые были созданы нами. Методы, которые наследуются от TelegramLongPollingBot, здесь не описываются.
___Зависимости:___ BotConfig

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void | sendMessage(SendMessage message) | Отправляет ответ пользователю
void | sendMessage(EditMessageText message) | -

# ChoosingAction
___Описание:___ Переопределяет полученные данные в требуемый класс или метод, через switch, для разгрузки класса [KindHandsBot](https://www.notion.so/KindHandsBot-3bd823e81a7541b79f5e837e9808650a?pvs=21&gt)

___Зависимости:___ KindHandsBot, UserRepository, ForVolunteers

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void | textCommands(Update update) | Обрабатывает, введенный пользователем, текст или текстовые команды
boolean | checkUser(Update update) | Проверяет пользователя на блокировку
void | buttonCommands(Update update) | Обрабатывает, выбранную пользователем, кнопку.
void | menuShelterHandler(ProcessingBotMessages botMessages, String callbackData) | Обработка кнопок "меню приюта"

# ProcessingBotMessages
___Описание:___ Нужен для более удобной обработки и отправки ответов боту в виде класс `SendMessage`, для более удобного тестирования, а также не перегружать `KindHandsBot`

___Зависимости:___

___Методы:___  
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
SendMessage | startCommand() | Отправка сообщения при команде /start
SendMessage | defaultMessage() | Отправка сообщения при получении не корректных данных
EditMessageText | editExistMessage(String text) | Редактирование текста  существующего сообщения, на передаваемый параметром

# NavigationMenu
___Описание:___ Класс для обработки нажатых кнопок, в предлагаемом меню.

___Зависимости:___

___Методы:___ 
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
SendMessage | choosingShelter(long) | Выводит на экран кнопки выбора приюта.
EditMessageText | menuShelter(Update update, String shelter) | Редактирует сообщение, отправленное ботом на кнопки Меню приюта
SendMessage | returnMessage(String text) | Преобразования переданную строку в sendMessage.
SendMessage | blockedMessage() | Выводит сообщение заблокированному пользователю

# Shelter
___Описание:___ Интерфейс для вывода данных о приютах

___Наследники:___ DogShelter, CatShelter

___Методы:___ 
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
SendMessage | choosingShelter(long) | Выводит на экран кнопки выбора приюта.
EditMessageText | menuShelter(Update update, String shelter) | Редактирует сообщение, отправленное ботом на кнопки Меню приюта
SendMessage | returnMessage(String text) | Преобразования переданную строку в sendMessage.
SendMessage | blockedMessage() | Выводит сообщение заблокированному пользователю

# SendData


