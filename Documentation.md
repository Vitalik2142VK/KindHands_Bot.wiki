# Документация

##  Services
### `VolunteerService`

___Описание___: Работа с базой данных волонтеров. Принимает желающий стать волонтерами, а так же удаляет из БД. Отправляет уведомление волонтерам.

___Зависимости___: VolunteerRepository, UserRepository

___Используемые БД___:
[Volunteer](https://www.notion.so/Volunteer-c3826b4593d445b980390f051feaa731?pvs=21&gt), 
[User](https://www.notion.so/Users-e7e464885467446eb6dd19b9e52b3127?pvs=21&gt)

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

### `AnimalService`
___Описание:___ Работа с базой данных животных. Волонтер добавляет животное, а так же удаляет из БД.

___Зависимости:___

___Используемые БД:___

___Методы:___
Тип возвращаемого значения | Название и принимаемые аргументы | Краткое описание
-- | -- | --
  | getAllAnimals() | Возвращает список всех животных
String | addAnimal | Добавляет в БД новое животное
String | changeStatusAnimal | Меняет статус животного
String | removeAnimal(Long id) | Удаляет животное из БД

### `UserService`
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

