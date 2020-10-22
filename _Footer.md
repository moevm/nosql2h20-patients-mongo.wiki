Модель данных
MONGO
Одна сущность – заболевший. Каждый заболевший ­– новый документ, идентификатором является номер телефона заболевшего.



![](https://github.com/moevm/nosql2h20-patients-mongo/blob/master/docs/mongo.jpg)


В каждом документе есть поля Number – string, name – string, DateOfBirth – date, City – string, Country – string, Contacts, Diseases – массивы строк. Dynamics – вложенный документ  В Contacts есть полz string (номера контактировавшего). В Dynamics есть поля Symptom – string (симптом), sDate – date (дата проявления симптома). В Diseases есть поле Disease – string (болезнь).
Оценка объема
Пусть строки в среднем используют 25 байт. Дата занимает 8 байт. Contacts имеет k контактов, Dynamics – m симптомов. Diseases – l болезней. Тогда i­-ый документ занимает памяти:
 Vi = 25*4+8+25k+33m+25l=108+25(k+l)+33m
Тогда:
 V = (108+25(k+l)+33m)N
Тогда при k = 3, m = 5, l = 2, для 1000 пациентов объем занимаемой памяти будет V = 398000 байт
Запросы:
Добавить больного: db.test.insertOne({"number":"+123456789",  "name":"Putin Vladimir Vladimirovich", "dateOfBirth": new Date("2018-03-10"), “city” :”Moscow”, “country”:”Russia”, "contacts":["Luntik","Medvedev Dmitriy Anatolevich"],"symptoms":[{"symptom":"kashel",“sDate”:new Date("2019-03-10")},{"symptom":"nasmork","date":new Date("2020-03-10")}],"diseases":["koronavirus","angina"]})
Вывести всех больных: db.test.find({})
Вывести все контакты больного с именем “FIO”: db.test.find({“name”:”FIO”},{_id:0, contacts:1})
Вывести все сопутствующие болезни больного с именем “FIO”: db.test.find({“name”:”FIO”},{_id:0, diseases:1})
Вывести имя по номеру телефона +1234: db.test.find({“number”:”+1234”},{_id:0, name:1})
Вывести количество больных: db.test.count()
Вывести количество больных из России: db.test.count({country : “Russia”})
