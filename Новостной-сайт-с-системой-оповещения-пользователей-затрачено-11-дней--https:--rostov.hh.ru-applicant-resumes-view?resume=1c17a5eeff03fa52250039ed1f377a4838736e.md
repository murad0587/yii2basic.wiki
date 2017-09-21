### Здравствуйте. Тут я коротко постараюсь описать систему оповещений.
Ниже структура базы данных приложения

![Структура базы](https://pageshot-usercontent.net/images/b230e993-ba76-40cf-b6c4-5e4c8417a390.png) 

И так, как же работает система оповещений.
В первую очеред, пользователь должен быть подписан на оповещение сайта.
По умолчанию, при регистрации, я добавляю пользователя в список подписчиков сайта. (_subscribers_)

Далее, при входе в меню настроек профиля, можно увидеть варианты оповещения, которые мы предоставляем в данный момент.
по умолчанию, mail and interface. 
Пополнить список оповещений можно добавив новый тип в таблицу _notification_options_

На этом, пользовательские настройки закончены. 

***

### Описание модуля
При проектировании я использовал встроенные события моделей Yii2 **afterInsert**, **afterUpdate **и.т.д.
В зависимости от события модели, трегирм событие модуля. 
Например при события afterInsert модели [UsersActiveRecord](https://github.com/murad0587/yii2basic/blob/master/models/UsersActiveRecord.php) мы тригерим событие модуля newUser и передаем соответствующий событию объект NewUserEvent

`NotificationModule::getInstance()->trigger(`
                    `NotificationModule::EVENT_NEW_USER, new \app\modules\notification\events\users\NewUserEvent([`
                `'changedAttributes' => $attributes,`
                    `])`
            `);`
Обработчиком выступает метод handle.

Регистрируем события в методе init() в главном классе модуля

При проектировании модуля применил паттерн проектирования Observer
Наблюдателями выступают классы реализующие функционал оповещений. У нас их тут два MailObserver and NotificationObserver

Субъектом выступает главный класс модуля.
UML диаграмма для наглядности

![UML](https://1.downloader.disk.yandex.ru/disk/1d305c4052754e70b8c1b394b9a510eabdf6ccbd148f4a70c3a84d43d615ea4c/59c46089/OE7SqDj6rukQHibCbFKCzncpluJ-a7a-vuD-SHXC-09Em2bb9tBkJWDhud6sJdm6Hkr3-Pql308h2ZYzNzeBbQ%3D%3D?uid=159082122&filename=UML.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=30467&hid=30d134ff2bba84d9c08cddb3da43be77&media_type=image&tknv=v2&etag=5ff7f150d4d31b88cb87322c91a0b944)

Далее на основе события, принимается решение о типе оповещения. 
