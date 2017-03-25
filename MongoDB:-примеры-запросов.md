# find() 
_Аналог команды **select** в MySQL._

Синтаксис: **db.имя_коллекции.find(query,projection)**

Аргументы:
* query - условие отбора для выбора тех документов из коллекции, которые  удовлетворяют критерию.
* projection - определяет поля, которые должны попасть в результат (1 или true - включить поле, 0 или false - исключить поле)

Примеры:

Выбрать все документы из коллекции collect:

    db.collect.find()

Выбрать документы из коллекции collect, у которых значение в поле Event равно string1 или string2:

    db.collect.find({ "Event": {"$in": ["string1", "string2"]}})

Выбрать документы из коллекции collect, у которых в поле Time значение больше или равно 2016-05-13T15:25:01.908Z :

    db.collect.find({"Time": {"$gte":ISODate("2016-05-13T15:25:01.908Z")}})

Вернуть все документы из коллекции collect с выводом двух полей _id и Event:

    db.collect.find({},{"Event":1})


# aggregate()
_Аналог команды **group by** в MySQL_

Cинтаксис: **db.имя_коллекции.aggregate(pipeline, options)**
Аргументы:
* pipeline - определяет последовательность операций агрегирования документов по принципу конвеера
* options - дополнительные параметры (explain, allowDiskUse, cursor и пр.) - необязательный аргумент.

Пример:

    db.collect.aggregate(
    [
      {
      "$match": { "Event": {"$in": events}, "Time": {"$gte": date_from, "$lte": date_to} }
      },
      {
      "$group": 
         { 
         "_id": {"year": {"$year": "$Time"},
         "month": {"$month": "$Time"}, 
         "day": {"$dayOfMonth": "$Time"},
         "hour": {"$hour": "$Time"},
         "Event": "$Event"},
         "count": {"$sum": 1}
         }
      }
