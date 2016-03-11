# SURVARIUM API

## Общая информация 
API сервер принимает GET-запросы и отвечает JSON-объектом

## Использование
Это рекомендумый клиент для использовани API api.survarium.com.
Вы можете установить его черезер Composer добавив следубщие строки в Ваш composer.json

```
{
    "require" : {
        "survarium/api" : "dev-master@dev"
    }
}
```

Если Вы не используете Composer Вам необходимо добавить следующие строки в Ваш php скрипт.

```
require  DIR  . '/autoload.php'; 
```
где DIR - путь к корневой директории клиента API.
Вы можете использовать объект $survariumApi для получения желаемой информации:

```
$survariumApi = new \Survarium\Api\SurvariumApi('test', 'test');
$maxMatchId = $survariumApi->getMaxMatchId(); 
```

## Регистрация 
Для того чтобы получить персональные ключи для доступа к API Вам необходимо заполнить регистрационую форму на http://api.survarium.com/register и приять Условия Использования API.
 
## Общая информация 
Api сервер примает запросы методом GET 
ответом сервера является json объект  
http://api.survarium.com/v1.0/getnicknamesbypidarray?pids=17083592333428139024%2C7542784095223883934  
http://api.survarium.com/v1.0/getmatchstatisticbyid?matchid=3200430&language=russian  
http://api.survarium.com/v1.0/getuserdatabypid?pid=17083592333428139024&language=russian  
http://api.survarium.com/v1.0/getclansamount  

**Доступные url, примеры:**  
http://api.survarium.com/v1.0/getmatchescountbypid?pid=17083592333428139024  
http://api.survarium.com/v1.0/getpublicidbynickname?nickname=%D0%A3%D0%B1%D0%B8%D1%82%D1%8C+%D0%B2%D1%80%D0%B0%D0%B3%D0%B0  
http://api.survarium.com/v1.0/getmatchesidbypublicid?pid=17083592333428139024&matchAmount=20&offset=0  
http://api.survarium.com/v1.0/getnicknamesbypidarray?pids=17083592333428139024%2C7542784095223883934  
http://api.survarium.com/v1.0/getmatchstatisticbyid?matchid=3200430&language=russian  
http://api.survarium.com/v1.0/getuserdatabypid?pid=17083592333428139024&language=russian  
http://api.survarium.com/v1.0/getclansamount  
http://api.survarium.com/v1.0/getclans?amount=20&offset=0  
http://api.survarium.com/v1.0/getclaninfo?clanid=1  
http://api.survarium.com/v1.0/getclanmembers?clanid=1  
http://api.survarium.com/v1.0/getslotsdict?language=english  
http://api.survarium.com/v1.0/getitemsdict?language=russian  
http://api.survarium.com/v1.0/getmapsdict?language=russian  
http://api.survarium.com/v1.0/getnewmatchesfrom?timestamp=1451001600&limit=10&offset=0  
http://api.survarium.com/v1.0/getuserskills?pid=12886876036947614728  



## Методы API
Для запросов используются методы класса src/SurvariumAPI

**getMaxMatchId()**  
возращает максимальный идентификатор сыгранного матча

**matchesCountByPublicId($pid)**  
возращает количество матчей сыгранных пользователем с заданным публичным идентификатором  
string $pid - публичный идентефикатор пользователя 

**getPublicIdByNickname($nickname)**  
Возращает публичный идентификатор пользователя по его никнейму  
string $nickname - никнейм пользователя

**getMatchesIdByPublicId($pid, $amount, $offset)**  
Возращает заданное количество идентификаторов матчей в которых участвовал пользователь с фиксированным отступом от последнего проведенного матча     
string $pid - публичный идентефикатор пользователя   
int $amount (max:20) - максимальное количество возращаемых идентификаторов матчей 
int $offset - отступ матчей от последнего сыгранного   

**getNicknamesByPublicIds($pidArray)**  
Возращает массив никнеймов для массива публичных идентификаторов аккаунтов   
array $pidArray - массив содержащий публичные идентификаторы пользователей

**getMatchStatistic($matchId, $localization)**  
Возращает статистику матча по его идентификатору в указанной локализации.   
Примечание. Минимальный доступный матч имеет идентификатор 2253073. Минимальный доступный матч с расширенной статистикой имеет идентификатор 3096798.  
int $matchId - идентификатор матча  
enum $localization ('russian', 'english') - язык ответа сервера  


**getUserData($pid, $localization)**  
Возращает базовую информацию о пользователе и содержимом его профилей в указанной локализации.
Примечение. Каждый патч все вещи из профелей перемещаются в инвентарь и не будут доступны по этому запросу.  
string $pid - публичный идентефикатор пользователя   
enum $localization ('russian', 'english') - язык ответа сервера   

**getClanAmounts()**  
Возвращает количество активных кланов в игре

**getClans($amount, $offset)**  
Возращает id и названия кланов отсортированных по elo рейтингу клана.  
int $amount - количество кланов   
int $offset - сдвиг запрашиваемых кланов от клана с самым высоким elo рейтингом  
 
**getClanInfo($clanId)**  
Возращает инфомацию о клане с заданным идентификатором   
int $clanId - Идентификатор клана

**getClanMembers($clanId)**  
Возращает список членов клана c заданным идентификатором  
int $clanId - Идентификатор клана

**getSlotsDict($localization)**  
Возращает полный словарь слотов профилей персонажа в указанной локализации  
enum $localization ('russian', 'english') - язык ответа сервера

**getItemsDict($localization)**  
Возращает список доступных игровых предметов в заданной локализации  
enum $localization ('russian', 'english') - язык ответа сервера

**getMapsDict($localization)**  
Возращает словарь игровых карт с их игровыми режимами и погодой   
enum $localization ('russian', 'english') - язык ответа сервера

**getNewMatches($timestamp, $limit = 20, $offset = 0)**  
Возращает заданное количество идентификаторов матчей проведенных начиная с указанного периода с заданным отступом отсортированых по возрастанию даты добавления матчей в статистику и возрастанию match_id.
Примечание. Возвращает хэш вида [идентефикатор матча => дата импорта матча в статистику](не [match_id => дата_начала_матча]).   
int $timestamp - минимальный unixtimestamp добавления матча в статистику   
int $limit (max 50) - количество возращаемых матчей   
int $offset  - сдвиг возращаемых матчей от минимального соотвествующего критериям запроса   

**getUserSkills($pid)**  
Возращает список скилов и их уровнеь для пользователя заданного публичным идентификатором
string $pid - публичный идентефикатор пользователя 

**Запрос на получение ключей**  
Для того, чтобы получить персональные ключи для доступа к Survarium API,
необходимо зарегистрироваться на странице регистрации http://api.survarium.com/register.
Персональные ключи будут отправлены на зарегистрированный Вами e-mail

## Ограничения:

**Частота запросов**  
Максимальная частота запросов отправляемых одним аккаунтом не может превышать 30 запросов в секунду, с минимальным интервалом меежду двумя последовательными запросами 

### Коды ошибок:  
1 - Произошла неизвестная ошибка.  
2 - Неверные параметры в заголовке запроса.  
3 - Авторизация пользователя не удалась.  
4 - Слишком много запросов в секунду.  
5 - Недопустимые аргументы или запрашиваемые данные не существуют.  