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


___Зависимости___: `ChoosingAction`, `BotConfig`


___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void|onUpdateReceived(Update) | Основной метод для работы бота. При первом обращении с командой '/start' к боту, высылается приветствие. При обращении с командой '/start' более одного раза приветствие уже не высылается.
void |sendMessage(SendMessage), sendMessage(EditMessageText)| Методы для отправки ответа пользователю.



## `VolunteerService`

___Описание___: Работа с БД волонтеров. Принимает желающих стать волонтерами, а так же удаляет из БД. Отправляет уведомление волонтерам. Дает доступ к БД животных, проверка отчетов.

___Зависимости___: `VolunteerRepository`, `UserRepository`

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

___Зависимости:___ `AnimalsRepository`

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

___Зависимости:___ `UserRepository`

___Используемые БД:___ [Users](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships)

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String | addUserBlacklist(Long id, String messageBlock) |Метод добавляет пользователя в черный список, с указанной причиной
String | addUserAnimal(Long idUser, Long idAnimal) | Метод добавляет пользователю, взятое им, животное.
String | extendProbationPeriod(Long id, Integer term) | Метод продлевает испытательный срок пользователю.
Collection<User>| needVolunteerHelper() | Метод получения всех пользователей, запросивших  помощь волонтера.
String | isNeedHelp(Long id)| Метод для изменения значения поля needHelp у пользователя после оказания помощи.


***
# Shelters

## ProcessingBotMessages

___Описание:___ Класс для обработки и отправки сообщений.

___Зависимости:___ `UserRepository`, `ReportAnimalRepository`, `ReportAnimalPhotoRepository`,  `TamedAnimalRepository`, `VolunteersRepository` 

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
SendMessage | startCommand()| Отправка сообщения при старте бота.
EditMessageText |reportAnimalCommand()| Переводит статус бота на принятие отчета от пользователя.
EditMessageText |setUserContactCommand()| Переводит статус бота на принятие контактных данных от пользователя.
EditMessageText | becomeVolunteerCommand()|Переводит статус бота на стать волонтером.
SendMessage |setReportAnimalPhoto(java.io.File photo)|Создает отчет и добавляет, переданную пользователем фотографию без текста.
ReportAnimalPhoto |saveReportPhoto(File photo)|Сохранение фотографий отчетов.
SendMessage |setReportAnimal() |В созданном ранее отчете, добавляет описание от пользователя.
SendMessage | setNumberPhoneUser() |Проверка и сохранение номера телефона пользователя.
SendMessage | setFullNameUser()|Проверка и сохранение полного имени пользователя.
SendMessage | becomeVolunteer()|Создает желающего стать волонтером.
SendMessage | defaultMessage()| Отправка сообщения при вводе некорректных данных со стороны пользователя.
byte[] | makeLoweredPhoto(Path photo)| Метод для уменьшения размера фотографии.
EditMessageText | editExistMessage(String text) | Метод для редактирования существующего сообщения бота.
SendMessage | returnMessage(String text)| Преобразования Строки в sendMessage.
SendMessage | blockedMessage(User user)|  Отправка сообщения для заблокированных пользователей.
void | changeStateBot(BotState botState, long chatId)| Меняет статус бота для пользователя на NULL.
SendMessage | returnMessageUser(User user, String text) |  Oтправка сообщения пользователю.
EditMessageText | userNeedHelp()|Пользователь запроси помощь волонтера и получил сообщение об этом, меняется значение поля needHelp.

##  ActionOnTime

___Описание:___ Класс для отправки сообщений по времени.

___Зависимости:___ `KindHandsBot`,  `TamedAnimalRepository`, `TamedCatRepository`,`TamedDogRepository`

___Используемые БД:___ [DB](https://github.com/Vitalik2142VK/KindHands_Bot/wiki/Database-structure-and-relationships)


___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void | sendDailyReportReminder()| Метод для отправки напоминания усыновителю об отправке отчета.  @Scheduled(cron = "0 00 18 * * *") // каждый день в 18 всем усыновителям.
void | sendDailyReportNotReceived() | Метод для отправки сообщения усыновителю "Нет отчета".   @Scheduled(cron = "0 00 21 * * *") // каждый день в 21 всем усыновителям, не приславшим отчет
void | checkDailyReportReceived() | Метод выявления тех, кто не отправлял отчет уже больше 2 дней.  @Scheduled(cron = "0 30 21 * * *") // каждый день в 12

## CheckMethods

___Описание:___ Класс для методов, проверяющих полученные данные.

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String | checkNumberPhone(String phone)| Метод проверки и приведения телефонного номера к формату +7(ххх)ххх-хх-хх
List <String> | checkFullName(String fullName)| Метод проверки полного имени пользователя

## MessagesBotFromControllers

___Описание:___ Отправляет зарегистрированным пользователям сообщения в боте, отправленные из контроллеров.

___Зависимости:___ `KindHandsBot`

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
void | sendMessageUser(User user, String message) | Отправляет пользователю сообщение в боте.
void | sendMessageUsers(List<User> users, String message)| Отправляет группе пользователей сообщение в боте.


## NavigationMenu

___Описание:___ Класс для отображения кнопок пользователю и возвращения результата вывода.

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
SendMessage  | choosingShelter(long chatId) | Метод, выводящий на экран кнопки выбора приюта.
EditMessageText | menuShelter(Update update, String shelter)| Метод, выводящий на экран кнопки "меню" приюта.
EditMessageText | menuAssistShelter(Update update)| Метод, выводящий на экран кнопки меню "Помощь приюту".
EditMessageText | menuShelterInfo(Update update, String shelter)| Метод, выводящий на экран кнопки меню "Узнать информацию о приюте".
EditMessageText | menuHowGetAnimalFromShelter(Update update, String shelter)| Метод, выводящий на экран кнопки меню "Как взять животное из приюта".
InlineKeyboardButton |createButton(String text, String callbackData)| Метод, для создания кнопки.


***
# SendAnimalData

## SendAnimalData

___Описание:___ Функциональный интерфейс для классов `SendCatData`, `SendDogData`.

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String | PrintTheAnimalIntroductionRules() | Метод выдает правила знакомства с животным до того, как забрать его из приюта.
String |printListOfDocuments()|  Метод выдает список документов, необходимых для того, чтобы взять животное из приюта.
String | printRecommendationsForTransporting() | Метод выдает список рекомендаций по транспортировке животного.
String | printRecommendationsForHouseSmallAnimal() |  Метод выдает список рекомендаций по обустройству дома для щенка/котенка.
String | printRecommendationsForHouseAdultAnimal()| Метод выдает список рекомендаций по обустройству дома для взрослого животного.
String | printRecommendationsForHouseDisabledAnimal()| Метод выдает список рекомендаций по обустройству дома для животного с ограниченными возможностями (зрение, передвижение).
String | printRejectionReason()|  Метод выдает список причин, почему могут отказать и не дать забрать собаку из приюта.

###  SendDogData

___Описание:___ Класс для отправки сообщений для приюта собак. Расширяет SendAnimalData. Здесь описываются только дополнительные методы.

___Зависимости:___ `SendAnimalData`

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
String | printInformationToVerifiedDogHandlers() | Метод выдает рекомендации по проверенным кинологам для дальнейшего обращения к ним
String | printInitialCommunicationCynologistAdvices() | Метод выдает советы кинолога по первичному общению с собакой

###  SendCatData

___Описание:___ Класс для отправки сообщений для приюта кошек. Расширяет SendAnimalData.

___Зависимости:___ `SendAnimalData`








