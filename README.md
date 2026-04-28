<div align="center">

# <a href="https://github.com/pkoshara/">pkoshara</a><a href="https://github.com/pkoshara/zapretROBLOX">/zapretROBLOX</a> <img src="https://s3.radikal.cloud/2025/12/16/i-3071b0a0c898e3373.webp" height=28 />

Альтернатива https://github.com/Flowseal/zapret-discord-youtube  (с добавлением своих доменов)

</div>

> [!CAUTION]
>
> ### ВНИМАНИЕ
> Я не хотел оскорбить или украть zapret-discord-yotube, я просто его модицировал и улучшил, я уважаю создателя zapret-discord-youtube.
> Также у меня есть FunPay, так что если вы пришли с гайда, то это моя прога.
> Если прога не работает, то купите пожалуйста <a href="https://t.me/starpubvpnbot">мой впн</a>🙏

> [!WARNING]
>
> ### АНТИВИРУСЫ
> Некоторые антивирусы могут ругаться на прогу, так что обходите их или отключайте. **ОТВЕТСТВЕННОСТЬ ПРИ ОТКЛЮЧЕНИИ БЕРЁТЕ НА СЕБЯ!**
>

> [!IMPORTANT]
> Все бинарные файлы в папке [`bin`](./bin) взяты из [zapret-win-bundle/zapret-winws](https://github.com/bol-van/zapret-win-bundle/tree/master/zapret-winws) и [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube). Вы можете это проверить с помощью хэшей/контрольных сумм. Проверяйте, что запускаете, используя сборки из интернета!

## ⚙️Использование

1. Включите Secure DNS
    * В Chrome - "Использовать безопасный DNS", и выбрать поставщика услуг DNS (выбрать вариант, отличный от поставщика по умолчанию)
    * В Firefox - "Включить DNS через HTTPS, используя: Максимальную защиту", затем "Выбрать поставщика" и вписать URL поставщика вручную, например можно использовать `https://dns.google/dns-query` (т.к. поставщик Cloudflare может быть заблокирован)
    * В Windows 11 поддерживается включение Secure DNS прямо в настройках ОС - [инструкция тут](https://www.howtogeek.com/765940/how-to-enable-dns-over-https-on-windows-11/). Рекомендуется, если вы пользуетесь Windows 11

2. Скачайте архив (zip/rar) со [страницы последнего релиза](https://github.com/pkoshara/zapretROBLOX/releases)

3. Распакуйте содержимое архива.

4. Открывайте нужный файл. Рекомендуется general (ALT 6).bat или general (ALT 10).bat . Если не работает не одно из рекомендуемых, то пробуйте другие батники.

## ℹ️Краткие описания файлов

- [**`general.bat ...`**](./general.bat) - запуск стратегии вручную

  Запуск вручную можно использовать для проверки работоспособности стратегий. Работоспособность той или иной стратегии зависит от многих факторов. **Пробуйте разные стратегии (ALT, FAKE и другие), пока не найдёте рабочее для вас решение**

- [**`service.bat`**](./service.bat) - установка в автозапуск и другие функции:
  - <ins>**`Install Service`** - установка любой стратегии в автозапуск (services.msc)</ins>
  - **`Remove Services`** - удаление стратегии и WinDivert из служб
  - **`Check Status`** - проверка статуса обхода и служб (стратегии на автозапуске и WinDivert)
  - **`Run Diagnostics`** - диагностика на распространённые причины, по которым zapret может не работать.  
  В конце можно очистить кэш <img src="https://cdn-icons-png.flaticon.com/128/5968/5968756.png" height=11 /> `Discord`, что может помочь, если он неожиданно перестал работать
  - **`Check Updates`** - проверка на обновления
  - **`Switch Game Filter`** - переключение режима обхода для игр (и других сервисов, использующих UDP и TCP на портах выше 1023).  
  **После переключения требуется перезапуск стратегии.**  
  В скобках указан текущий статус (включено/выключено).
  - **`Switch ipset`** - переключение режима обхода сервисов из `ipset-all.txt`.  
  Полезно при тестировании, если не работает ресурс, который без zapret работает  
  В скобках указан текущий статус:
    - `none` - никакие айпи не попадают под проверку
    - `loaded` - айпи проверяется на вхождение в список
    - `any` - любой айпи попадает под фильтр  
  - **`Update ipset list`** - обновление списка `ipset-all.txt` актуальным из репозитория


## ☑️Распространенные вопросы и проблемы

### После запуска скрипта `general*` ничего не происходит

- После запуска стратегии (отдельным bat файлом, не через service), должен открыться winws.exe (обход), который можно увидеть в панели задач.  
Если этого не произошло, то переустановите прогу.

### Обход не работает / перестал работать

**ПЕРЕУСТАНОВИТЕ НАХУЙ**

### Не работает <img src="https://cdn-icons-png.flaticon.com/128/1384/1384060.png" height=18 /> YouTube

- Убедитесь что вы настроили Secure DNS.
- Отключите блокировщик рекламы, известно что YouTube начал с ними бороться.
- Пробуйте все другие стратегии (если раньше работало, но перестало).
- См. также [#251](https://github.com/Flowseal/zapret-discord-youtube/discussions/251) в zapret-discord-youtube.

### Не работает <img src="https://cdn-icons-png.flaticon.com/128/5968/5968756.png" height=18 /> Discord

- Желательно сначала узнать, на какой стратегии открывается сайт YouTube. Запустите эту стратегию.
- Проверьте Discord в браузере: https://discord.com/app. В браузере работает? Если работает, то можете пользоваться в нём.
- Если Discord и в браузере не работает, убедитесь что вы настроили Secure DNS, и после этого ещё раз пробуйте все стратегии. Бывает такое, что на одной стратегии YouTube работает, а Discord нет.
- См. также [#252](https://github.com/Flowseal/zapret-discord-youtube/discussions/252) в zapret-discord-youtube.

### Не работает <img src="https://s3.radikal.cloud/2025/12/16/i-3071b0a0c898e3373.webp" height=18 /> Roblox
- Если у вас просто пустота с кнопками "Повтор" и "Отмена", то попробуйте переустановить.
- Возможно у вас не запущена прога, после запуска откройте roblox.com, если не открывается то создайте [тему](https://github.com/pkoshara/zapretROBLOX/issues).
- Попробуйте отключить VPN (если он включен, проверьте)
- См. также [это](https://www.youtube.com/watch?v=HPqgSAaMRpY&pp=ygUo0YDQvtCx0LvQvtC60YEg0L_QvtCy0YLQvtGAINC-0YLQvNC10L3QsNIHCQk6CgGHKiGM7w%3D%3D) (обычно помогает).

### Не нашли своей проблемы
- Создайте её [тут](https://github.com/pkoshara/zapretROBLOX/issues).

## 🗒️Добавление адресов прочих ресурсов

Список адресов для обхода можно расширить, добавляя их в:
- [`list-general.txt`](./lists/list-general.txt) для доменов (поддомены автоматически учитываются)
- [`list-google.txt`](./lists/list-google.txt) для доменов компании Google (с обновления 1.4 используется во всех general)
- [`list-exclude.txt`](./lists/list-exclude.txt) для исключения доменов (например, если айпи сети указан в `ipset-all.txt`, но конкретный домен из этой сети не надо фильтровать)
- [`ipset-all.txt`](./lists/ipset-all.txt) для IP и подсетей
- [`ipset-exclude.txt`](./lists/ipset-exclude.txt) для исключения IP и подсетей

## ⚖️Лицензирование

Проект распространяется на условиях лицензии [MIT](https://github.com/pkoshara/zapretROBLOX/blob/main/LICENSE).

## 😭У меня нет ПК
- **Купи себе ПК!**
- Если нет денег то есть [решение](https://telegra.ph/OBHOD-ROBLOKSA-besplatnyj-12-07).
