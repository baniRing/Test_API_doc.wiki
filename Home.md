# Экспорт журнала звонков
API-запрос экспорта журнала звонков, позволяет получить свыше 30 параметров в удобном для вас формате.
Используя всего 1м запросом можно получить всю необходимую историю взаимодействия пользователя с сайтом и звонками.

В сочетании с [функционалом переадресации с помощью Webhook](https://help.ringostat.com/knowledge-base/article/pereadresaciya-zvonka-pri-pomoshchi-webhook-nomera) перед звонком клиента, вы можете проверить его номер на предмет повторности его звонка и/или наличие исходящего звонка для переадресации на менеджера, с которым ранее общался звонящий.

Обратите внимание, что при экспорте данных из журнала звонок установлено ограничение — нет возможности выгружать более 6500 звонков одним запросом. Чтобы экспортировать необходимые вам звонки, необходимо разбить период так, чтобы при одном запросе экспортировалось менее 6500 звонков.

## Основные параметры запроса:
Адрес API-запроса: https://api.ringostat.net/calls/list;<br>
Формат запросов — json или csv;<br>
Метод — GET;<br>
Auth-ключ.

<table><tbody><tr><td><p class="no-margin"><b>Имя параметра</b></p></td><td><p class="no-margin"><b>Описание</b></p></td><td><p class="no-margin"><b>Значение по умолчанию</b></p></td></tr><tr><td><p class="no-margin"><code>export_type</code></p></td><td><p class="no-margin">Формат выгрузки данных: <code>json</code> или <code>csv</code></p></td><td><p class="no-margin"><code>json</code></p></td></tr><tr><td><p class="no-margin"><code>from</code></p></td><td><p class="no-margin">Начальные дата и время экспорта в формате <code>YYYY-MM-DD HH:MM:SS</code></p></td><td><p class="no-margin">значение <code>to</code> минус 24 часа</p></td></tr><tr><td><p class="no-margin"><code>to</code></p></td><td><p class="no-margin">Конечные дата и время экспорта в формате <code>YYYY-MM-DD HH:MM:SS</code><br>(данные будут получены за период до указанной даты, не включая ее)</p></td><td><p class="no-margin">текущие дата и время</p></td></tr><tr><td><p class="no-margin"><code>fields</code></p></td><td><p class="no-margin">Список полей для выборки из журнала звонков, разделённых запятой;</p></td><td><p class="no-margin"><code>calldate, caller, dst</code></p></td></tr><tr><td><p class="no-margin"><code>filters</code></p></td><td><p class="no-margin">Фильтры, для выборки данных подпадающих под условие по значением полей</p></td><td><p class="no-margin"><code>нет</code></p></td></tr><tr><td><p class="no-margin"><code>merge</code></p></td><td><p class="no-margin">Объединение выборки по номеру звонящего:<br><code>0</code> – не объединять;<br><code>1</code> – объединять за каждые 24 часа;<br><code>2</code> – объединять за всё время;<br></p></td><td><p class="no-margin"><code>0</code> – не объединять;</p></td></tr><tr><td><p class="no-margin"><code>order</code></p></td><td><p class="no-margin">Сортировка выборки</p></td><td><p class="no-margin"><code>текущие дата и время</code></p></td></tr></tbody></table>


## Поля для выборки
За основными параметрами следуют поля для выборки. Для добавления полей используется ключ fields. Он позволяет добавить одно или несколько значений разделённые запятыми.


<table style="margin-top:15px;">
<thead>
<tr>
<th>
Параметр
</th>
<th>
Описание
</th>
</tr>
</thead>
<tbody>
<tr>
<td>
<code>caller</code>
</td>
<td>
Номер звонящего
</td>
</tr>
<tr>
<td>
<code>dst </code>
</td>
<td>
Куда звонили
</td>
</tr>
<tr>
<td>
<code>pool_name</code>
</td>
<td>
Имя пула, в котором расположен номер
</td>
</tr>
<tr>
<td>
<code>disposition</code>
</td>
<td>
Статус звонка
</td>
</tr>
<tr>
<td>
<code>calldate</code>
</td>
<td>
Дата и время звонка
</td>
</tr>
<tr>
<td>
<code>category_mark</code>
</td>
<td>
Ценность звонка
</td>
</tr>
<tr>
<td>
<code>duration</code>
</td>
<td>
Длительность звонка(ожидание + разговор)
</td>
</tr>
<tr>
<td>
<code>call_type</code>
</td>
<td>
Тип звонка( входящий / исходящий / callback)
</td>
</tr>
<tr>
<td>
<code>waittime</code>
</td>
<td>
Время ожидания ответа на звонок
</td>
</tr>
<tr>
<td>
<code>billsec</code>
</td>
<td>
Длительность разговора
</td>
</tr>
<tr>
<td>
<code>connected_with</code>
</td>
<td>
С кем соединен
</td>
</tr>
<tr>
<td>
<code>call_counter</code>
</td>
<td>
Какой по счету звонок
</td>
</tr>
<tr>
<td>
<code>proper_flag</code>
</td>
<td>
Статус звонка: Целевой
</td>
</tr>
<tr>
<td>
<code>repeated_flag</code>
</td>
<td>
Статус звонка: Повторный
</td>
</tr>
<tr>
<td>
<code>utm_source</code>
</td>
<td>
Источник перехода
</td>
</tr>
<tr>
<td>
<code>utm_medium</code>
</td>
<td>
Канал перехода
</td>
</tr>
<tr>
<td>
<code>utm_campaign</code>
</td>
<td>
Кампания объявления
</td>
</tr>
<tr>
<td>
<code>utm_content</code>
</td>
<td>
Содержание объявления
</td>
</tr>
<tr>
<td>
<code>utm_term</code>
</td>
<td>
Ключевое слово объявления
</td>
</tr>
<tr>
<td>
<code>uniqueid</code>
</td>
<td>
id звонка в системе Ringostat
</td>
</tr>
<tr>
<td>
<code>category_number</code>
</td>
<td>
Категория звонка
</td>
</tr>
<tr>
<td>
<code>employee_number</code>
</td>
<td>
Код сотрудника
</td>
</tr>
<tr>
<td>
<code>employee_mark</code>
</td>
<td>
Оценка сотруднику за звонок
</td>
</tr>
<tr>
<td>
<code>client_id</code>
</td>
<td>
UUID посетителя
</td>
</tr>
<tr>
<td>
<code>remote_ip</code>
</td>
<td>
IP посетителя
</td>
</tr>
<tr>
<td>
<code>refferrer</code>
</td>
<td>
URL адрес страницы, с которой посетитель перешёл на сайт
</td>
</tr>
<tr>
<td>
<code>landing</code>
</td>
<td>
Страница входа посетителя
</td>
</tr>
<tr>
<td>
<code>recording</code>
</td>
<td>
Ссылка на аудиозапись
</td>
</tr>
<tr>
<td>
<code>recording_wav</code>
</td>
<td>
Ссылка на аудиозапись в формате wav
</td>
</tr>
<tr>
<td>
<code>call_card</code>
</td>
<td>
Ссылка на карточку звонка для номера, с или на который звонили
</td>
</tr>
<tr>
<td>
<code>additional_number</code>
</td>
<td>
Добавочный номер, введенный при звонке на Голосовое меню IVR
</td>
</tr>
<tr>
<td>
<code>has_recording</code>
</td>
<td>
Значение 1 или 0, в зависимости от того, был ли записан разговор при звонке
</td>
</tr>
<tr>
<td>
<code>scheme_name</code>
</td>
<td>
Название схемы переадресации, на которую был направлен звонок
</td>
</tr>
<tr>
<td>
<code>duration_ms</code>
</td>
<td>
Длительность разговора в миллисекундах (duration*1000)
</td>
</tr>
<tr>
<td>
<code>employee_fio</code>
</td>
<td>
ФИО сотрудника из раздела "Настройки" – "Сотрудники"
</td>
</tr>
<tr>
<td>
<code>department</code>
</td>
<td>
название отдела/отделов, к которым относится сотрудник
</td>
</tr>
<tr>
<td>
<code>caller_number</code>
</td>
<td>
номер, который отобразился клиенту при исходящем звонке
</td>
</tr>
</tbody>
</table>


## Фильтры выборки
Фильтры необходимы для выборки звонков по заданным параметрам.
Фильтр состоит из имени поля, символа сравнения и значением в соответствующей последовательности.
Для добавления фильтра используется ключ filters, который позволяет добавлять один или несколько фильтров разделённых запятыми.

## Объединение и сортировка
Объединение звонков по номеру звонящего используется для группировки данных по звонкам и облегчения визуального восприятия выгруженных данных.
Для объединения звонков используется ключ merge и по умолчанию равен 0

Сортировка, это один из инструментов группировки выгруженных данных.
Для сортировки данных используется ключ order и по умолчанию равен calldate%20asc


<table>
<thead>
<tr>
<th>
Имя параметра
</th>
<th>
значение параметра
</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="4">
<code>merge</code>
</td>
</tr>
<tr>
<td>
<code>0</code> – объединять за каждые сутки;
</td>
</tr>
<tr>
<td>
<code>1</code> – объединять за каждые сутки;
</td>
</tr>
<tr>
<td>
<code>2</code> – объединять за каждые сутки;
</td>
</tr>
<tr style="border-top:2px solid #4caf50">
<td rowspan="3">
<code>order</code>
</td>
</tr>
<tr style="border-top:2px solid #4caf50">
<td>
<code>asc</code> – по возрастанию;
</td>
</tr>
<tr>
<td>
<code>desc</code> – по убиванию;
</td>
</tr>
</tbody>
</table>


### Пример запроса:


	"info": {
		"_postman_id": "c918796d-f887-4e54-8662-acb69554c0e7",
		"name": "Ringostat API",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json",
		"_exporter_id": "24714432"
	},
	"item": [
		{
			"name": "Export call log",
			"request": {
				"method": "GET",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"type": "text"
					},
					{
						"key": "Auth-key",
						"value": "unique_auth_key_value",
						"type": "text"
					}
				],
				"url": {
					"raw": "https://api.ringostat.net/calls/list?export_type=json&from=2019-06-01%2000:00:00&to=2019-06-18%2023:59:59&fields=calldate,caller,dst,pool_name,disposition,category_mark,duration,call_type,waittime,billsec,connected_with,call_counter,proper_flag,repeated_flag,utm_source,utm_medium,utm_campaign,utm_content,utm_term,uniqueid,category_number,employee_number,employee_mark,client_id,remote_ip,refferrer,landing,recording,recording_wav,call_card,additional_number,has_recording,scheme_name,duration_ms,employee_fio,department,caller_number",
					"protocol": "https",
					"host": [
						"api",
						"ringostat",
						"net"
					],
					"path": [
						"calls",
						"list"
					],
					"query": [
						{
							"key": "export_type",
							"value": "json"
						},
						{
							"key": "from",
							"value": "2019-06-01%2000:00:00"
						},
						{
							"key": "to",
							"value": "2019-06-18%2023:59:59"
						},
						{
							"key": "fields",
							"value": "calldate,caller,dst,pool_name,disposition,category_mark,duration,call_type,waittime,billsec,connected_with,call_counter,proper_flag,repeated_flag,utm_source,utm_medium,utm_campaign,utm_content,utm_term,uniqueid,category_number,employee_number,employee_mark,client_id,remote_ip,refferrer,landing,recording,recording_wav,call_card,additional_number,has_recording,scheme_name,duration_ms,employee_fio,department,caller_number"
						}
					]
				}
			},
			"response": []
		}



