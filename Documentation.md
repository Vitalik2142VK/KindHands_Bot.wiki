#  Services
## `ChoosingAction`

___Описание___: Переопределяет полученные данные в требуемый класс или метод.

___Зависимости___: `KindHandsBot`

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void |textCommands() | Метод для обработки, введенного пользователем, текста или текстовых команд.
 boolean|boolean checkUser(Update) | Метод для проверки пользователя на блокировку.
void  |buttonCommands() | Метод для обработки, выбранной пользователем, кнопки.
void  |menuShelterHandler(String) | Метод обработки кнопок "меню приюта".
void  |menuAssistShelterHandler(String) | Метод обратки кнопок меню "Помощь приюту".
void  |menuShelterInfoHandler(String) | Метод обработки кнопок меню "Узнать информацию о приюте".
void  |menuHowGetAnimalFromShelterHandler(String) | Метод обработки кнопок меню "Как взять животное из приюта".
void  |checkBotState()| Метод проверяет статус пользователя к боту.
String| errorMessage(), errorMessage(String), errorEditMessage(String)|Методы отправки сообщения пользователю, в случае возникновения ошибки.


## `KindHandsBot`

___Описание___: Основной класс для работы бота. Здесь описываются только методы, которые были созданы нами. Методы, которые наследуются от TelegramLongPollingBot, здесь не описываются.


___Зависимости___: ChoosingAction, BotConfig


___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void|onUpdateReceived(Update) | Основной метод для работы бота. При первом обращении с командой '/start' к боту, высылается приветствие. При обращении с командой '/start' более одного раза приветствие уже не высылается.
void |sendMessage(SendMessage), sendMessage(EditMessageText)| Методы для отправки ответа пользователю.



## `VolunteerService`

___Описание___: Работа с БД волонтеров. Принимает желающих стать волонтерами, а так же удаляет из БД. Отправляет уведомление волонтерам. Дает доступ к БД животных, проверка отчетов.

___Зависимости___: VolunteerRepository, UserRepository

___Используемые БД___: [Volunteers](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships),  [Users](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships), [Animals](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships)

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
List <ReportAnimal>| getReports() | Метод выводит не проверенные отчеты пользователей о животных.
String | changeStatusReport(Long id, String messageUser, ReportStatus reportStatus)|Метод меняет статус отчета, указанный волонтером.
String |addVolunteer(Long id) |Метод принимает кандидата в волонтеры.
String |deleteVolunteer(long id) | Метод удаления волонтера
List<Volunteer>| getAllVolunteers()| Метод получения всех действующих волонтеров.
List<Volunteer> | getAllBecomeVolunteers()| Выводит список всех желающих стать волонтером.

## `AnimalService`
___Описание:___ Работа с базой данных животных. Волонтер добавляет(удаляет) животное в (из) БД.

___Зависимости:___ AnimalsRepository

___Используемые БД:___ [Animals](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships)

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
Collection| getAllAnimals() |Метод возвращает список всех животных.
String | addAnimal(Animal animal)| Метод добавляет в БД новое животное.
String | changeStatusAnimal(Long id) | Метод меняет статус животного.
String | removeAnimal(Long id) | Метод удаляет животное из БД.

## `UserService`
___Описание:___ Работа с базой данных пользователей. Добавление животного пользователю. Связь с волонтером.

___Зависимости:___ UserRepository

___Используемые БД:___ [Users](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships)

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String | addUserBlacklist(Long id, String messageBlock) |Метод добавляет пользователя в черный список, с указанной причиной
String | addUserAnimal(Long idUser, Long idAnimal) | Метод добавляет пользователю, взятое им, животное.
String | extendProbationPeriod(Long id, Integer term) | Метод продлевает испытательный срок пользователю.
Collection<User>| needVolunteerHelper() | Метод получения всех пользователей, запросивших  помощь волонтера.
String | isNeedHelp(Long id)| Метод для изменения значения поля needHelp у пользователя после оказания помощи.
