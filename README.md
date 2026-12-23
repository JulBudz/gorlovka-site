# Горловка — учебный многостраничный сайт

**Опубликованная версия:** [https://julbudz.github.io/gorlovka-site/](https://julbudz.github.io/gorlovka-site/)

> Ссылка откроется после публикации репозитория `gorlovka-site` через GitHub Pages в аккаунте `JuliaBudz`.

Статический сайт для лабораторной работы по HTML5 и CSS. Конструкторы и JavaScript не используются.

## Запуск

1. Распакуйте архив в любую папку.
2. Откройте `index.html` двойным щелчком в современном браузере.
3. Для карты и фотогалереи требуется подключение к интернету: фотографии загружаются с Wikimedia Commons, карта — с OpenStreetMap.

Сайт состоит из шести страниц: главная (`index.html`), история (`history.html`), инфраструктура (`infrastructure.html`), культура (`culture.html`), о разработчике (`developer.html`) и обратная связь (`feedback.html`). Общие стили находятся в `style.css`. Страница разработчика оформлена без фотографии.

## Чеклист требований

- [x] 6 связанных страниц и навигационное меню на каждой.
- [x] Главная страница: описание города, 8 реальных фотографий, публикации/анонсы с датами и ссылками на источники.
- [x] История: таблица из 14 хронологических событий с кратким значением.
- [x] Инфраструктура: географическое положение, встроенная OpenStreetMap, 3 района и описание транспорта с оговоркой об изменчивости маршрутов.
- [x] Культура: музеи, театр, культурная площадка, деятели и источники.
- [x] Разработчик: Юлия Бааджи, студентка 3 курса; отдельная страница с описанием учебного проекта, без фотографии.
- [x] Горизонтальная диаграмма навыков через HTML `<progress>`; проценты обозначены как демонстрационные.
- [x] Форма: имя, email, сообщение, HTML5 `required`, `type=email`, ограничения длины и CSS-состояния `:valid` / `:invalid`.
- [x] CSS: адаптивная сетка, 3+ значения `position` (static, relative, absolute, fixed), `float`, комбинаторы и псевдоклассы/псевдоэлемент.
- [x] 56 разных HTML-тегов по всем страницам; использованы семантические элементы HTML5 по назначению.
- [x] Без конструктора сайта и без JavaScript.

## Изображения и лицензии

Восемь фотографий города встроены внешними адресами `Special:FilePath` Wikimedia Commons. Страница категории и карточки отдельных файлов содержат автора и условия лицензии:

- [Категория Horlivka в Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Horlivka)
- [Вид с плотины пруда](https://commons.wikimedia.org/wiki/File:%D0%92%D0%B7%D0%B3%D0%BB%D1%8F%D0%B4_%D1%81_%D0%BF%D0%BB%D0%BE%D1%82%D0%B8%D0%BD%D1%8B_%D0%BF%D1%80%D1%83%D0%B4%D0%B0_-_panoramio.jpg)
- [Посёлок и террикон Кочегарки](https://commons.wikimedia.org/wiki/File:%D0%92%D0%B8%D0%B4_%D0%BD%D0%B0_%D0%BF%D0%BE%D1%81%D0%B5%D0%BB%D0%BE%D0%BA_%D0%B8_%D1%82%D0%B5%D1%80%D1%80%D0%B8%D0%BA%D0%BE%D0%BD_%D0%9A%D0%BE%D1%87%D0%B5%D0%B3%D0%B0%D1%80%D0%BA%D0%B8_-_panoramio.jpg)
- [Озеро в Горловке](https://commons.wikimedia.org/wiki/File:Reflections_in_a_lake_in_Horlivka,_Ukraine_(68586359).jpg)
- [Панорама с террикона](https://commons.wikimedia.org/wiki/File:%D0%92%D0%B8%D0%B4_%D1%81_%D1%82%D0%B5%D1%80%D1%80%D0%B8%D0%BA%D0%BE%D0%BD%D0%B0_-_panoramio_(4).jpg)
- [Вид за реку](https://commons.wikimedia.org/wiki/File:%D0%92%D0%B8%D0%B4_%D0%B7%D0%B0_%D1%80%D0%B5%D1%87%D0%BA%D1%83_-_panoramio.jpg)
- [Пойма Корсуни](https://commons.wikimedia.org/wiki/File:%D0%9F%D0%BE%D0%B9%D0%BC%D0%B0_%D0%9A%D0%BE%D1%80%D1%81%D1%83%D0%BD%D0%B8_-_panoramio.jpg)
- [Промышленная панорама](https://commons.wikimedia.org/wiki/File:%D0%94%D0%BE%D0%BB%D0%B8%D0%BD%D0%B0_%D1%82%D1%80%D1%83%D0%B1_-_panoramio.jpg)
- [Опушка дубравы](https://commons.wikimedia.org/wiki/File:%D0%9E%D0%BF%D1%83%D1%88%D0%BA%D0%B0_%D0%B4%D1%83%D0%B1%D1%80%D0%B0%D0%B2%D1%8B_-_panoramio.jpg)

## Использованные справочные источники

- [Центральная городская библиотека Прокопьевска: «Горловка. Краткая история города» (PDF)](https://cbsprk.ru/images/kraevedenie/Gorlovka/istoria.pdf)
- [Енциклопедія історії України: Петро Горлов](https://resource.history.org.ua/cgi-bin/eiu/history.exe?C21COM=S&I21DBN=EIU&P21DBN=EIU&S21CNR=20&S21COLORTERMS=0&S21FMT=eiu_all&S21P01=0&S21P02=0&S21P03=TRN%3D&S21REF=10&S21STN=1&S21STR=Gorlov_P)
- [Донецкий горный информационный портал: история горно-заводского дела](https://www.donmining.info/2016/06/gorlov-istoriya-gornozavodskogo-dela.html)
- [Лента культуры Горловки](https://gorlovkanews.ru/culture)
- [Сообщение от 5 ноября 2026 года о ярмарке](https://gorlovkanews.ru/society/2026/11/05/119048.html)
- [OpenStreetMap](https://www.openstreetmap.org/)

Новостные карточки кратко пересказывают публикации и сохраняют их даты и ссылки; это не независимая проверка фактов. Статическая форма проверяет ввод, но не доставляет сообщения на сервер.


## Публикация на GitHub Pages

1. Создайте или откройте репозиторий `gorlovka-site` в аккаунте `JuliaBudz`.
2. Загрузите в корень репозитория содержимое этой папки: `index.html`, остальные HTML-страницы, `style.css` и `assets/`.
3. В настройках репозитория откройте **Pages**.
4. В разделе сборки выберите **Deploy from a branch**, ветку `main` и папку `/ (root)`, затем сохраните настройки.
5. После завершения публикации преподаватель сможет открыть сайт по адресу: https://julbudz.github.io/gorlovka-site/

Важно: сам архив не может опубликовать сайт в аккаунте GitHub. Если репозиторий или Pages ещё не настроены, сначала выполните эти шаги.
