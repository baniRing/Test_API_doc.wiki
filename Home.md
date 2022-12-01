# Экспорт журнала звонков
API-запрос экспорта журнала звонков, позволяет получить свыше 30 параметров в удобном для вас формате.
Используя всего 1м запросом можно получить всю необходимую историю взаимодействия пользователя с сайтом и звонками.

В сочетании с [функционалом переадресации с помощью Webhook](https://help.ringostat.com/knowledge-base/article/pereadresaciya-zvonka-pri-pomoshchi-webhook-nomera) перед звонком клиента, вы можете проверить его номер на предмет повторности его звонка и/или наличие исходящего звонка для переадресации на менеджера, с которым ранее общался звонящий.

Обратите внимание, что при экспорте данных из журнала звонок установлено ограничение — нет возможности выгружать более 6500 звонков одним запросом. Чтобы экспортировать необходимые вам звонки, необходимо разбить период так, чтобы при одном запросе экспортировалось менее 6500 звонков.

`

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

`


