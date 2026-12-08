# Задача для браузерного агента: проверить и поправить метатеги всех статей блога

Сайт на Тильде, проект **algorithmdubai.com**. Нужно пройти по всем опубликованным статьям блога, сверить метатеги с таблицей ниже и заменить те, что отличаются. Новые значения готовы, ничего не придумывай сам. После правок каждой страницы нажимай «Опубликовать».

Проверка сделана 8 декабря 2026 по живому сайту. На сайте 8 статей: 4 на русском и 4 на английском.

## Чего не делать

- Не трогать «HTML-код для вставки внутрь head» в **настройках сайта**: там код конверсий Google Ads. Работаем только с настройками **отдельных страниц**.
- Не менять адреса страниц, текст статей и блоки на странице.
- Не удалять код, который уже есть в HEAD страницы: новый код **добавляется в конец** поля.
- Не снимать страницы с публикации и не отправлять тестовые заявки.

## Где что лежит в Тильде

| Метатег | Где менять |
|---|---|
| Title, Description | Настройки страницы → Главное (поля «Заголовок» и «Описание») |
| og:title, og:description, og:image | Настройки страницы → Соцсети («Заголовок», «Описание», «Картинка»). Если стоит галочка «Использовать данные из раздела Главное», сними её. |
| hreflang | Настройки страницы → Дополнительно → HTML-код для вставки внутрь HEAD |

## 1. Что заменить

Меняй только строки из этой таблицы. Значения копируй целиком, вместе с кавычками-ёлочками и точками.

| Страница | Поле | Сейчас | Новое значение |
|---|---|---|---|
| /kak-vybrat-shkolu-v-dubae | Description | 160 символов, обрезается в выдаче | `Британская, американская или IB? Как читать рейтинг KHDA, когда подавать документы и как подготовить русскоязычного ребёнка к школе в Дубае. Пошаговый план.` |
| /podgotovka-k-shkole-v-dubae | Description | 164 символа, обрезается в выдаче | `Чек-лист готовности к школе для детей 5–6 лет: чтение, счёт, английский, внимание и самостоятельность. Как готовить ребёнка к российской и международной школе.` |
| /preparing-for-school-in-dubai | Description | 167 символов, обрезается в выдаче | `A school readiness checklist for ages 5-6: reading, maths, English, attention and independence. How to prepare for Russian and international schools.` |
| /dubai_family_info_ru | Соцсети: заголовок | Center Algorithm Dubai | `Жизнь в Дубае с детьми: гид для родителей` |
| /dubai_family_info_ru | Соцсети: описание | Educational, creative, and developmental programs… | `Роды, детский сад, школа, няня, врачи и досуг с детьми в Дубае. Гид от центра «Алгоритм».` |
| /dubai_family_info_ru | Соцсети: картинка | логотип в SVG | скачай https://algorithmdubai-production.up.railway.app/blog-images/dubai-marina-skyline.webp и загрузи |
| /living-in-dubai-with-kids | Title | Living in Dubai with Kids: Parent's Guide | `Living in Dubai with Kids: A Parent's Guide` |
| /living-in-dubai-with-kids | Description | 161 символ, обрезается в выдаче | `How to give birth in Dubai, choose a nursery and school, hire a nanny and find kids' activities. Documents, deadlines and tips for families moving to the UAE.` |
| /living-in-dubai-with-kids | Соцсети: заголовок | Center Algorithm Dubai | `Living in Dubai with Kids: A Parent's Guide` |
| /living-in-dubai-with-kids | Соцсети: описание | Educational, creative, and developmental programs… | `Birth, nursery, school, nannies, doctors and activities for kids in Dubai. A guide from Algorithm Training Center.` |
| /living-in-dubai-with-kids | Соцсети: картинка | картинка-заглушка PNG | та же: https://algorithmdubai-production.up.railway.app/blog-images/dubai-marina-skyline.webp |

## 2. Связать русский и английский гиды (hreflang)

У гида «Жизнь в Дубае с детьми» нет связки между языковыми версиями, у остальных трёх пар статей она есть. Добавь код **в конец** поля HEAD на **обеих** страницах: /dubai_family_info_ru и /living-in-dubai-with-kids. Код одинаковый.

```html
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/dubai_family_info_ru">
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/living-in-dubai-with-kids">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/living-in-dubai-with-kids">
```

Если в поле уже есть строки `hreflang` с этими адресами, не дублируй их.

## 3. Что уже в порядке, не трогать

| Страница | Что проверено |
|---|---|
| /kak-vybrat-shkolu-v-dubae | title, соцсети, canonical, hreflang, один H1, разметка Article + FAQ |
| /podgotovka-k-shkole-v-dubae | title, соцсети, canonical, hreflang, один H1, разметка |
| /zimnie-lagerya-v-dubae | title, description, соцсети, canonical, hreflang, один H1, разметка |
| /how-to-choose-a-school-in-dubai | title, description, соцсети, canonical, hreflang, один H1, разметка |
| /preparing-for-school-in-dubai | title, соцсети, canonical, hreflang, один H1, разметка |
| /winter-camps-dubai | title, description, соцсети, canonical, hreflang, один H1, разметка |

На английских страницах в исходном коде стоит `lang="ru"`: Тильда задаёт язык на весь проект. Скрипт в HEAD каждой английской статьи меняет его на `en`, ничего делать не нужно.

## 4. Проверка после публикации

Для каждой страницы из разделов 1 и 2:

1. Открой страницу на сайте в новой вкладке, нажми правой кнопкой → «Просмотр кода страницы».
2. Найди поиском (Ctrl+F) `<title>`, `name="description"`, `og:title`, `og:description`: значения совпадают с таблицей.
3. Для двух страниц гида найди `hreflang`: на каждой три строки, ru, en и x-default.
4. Если Тильда показывает старые значения, подожди минуту и обнови страницу с Ctrl+F5.

## Отчёт

По каждой строке таблицы из раздела 1 и по разделу 2: сделано / не сделано и почему. Отдельно напиши, если на какой-то странице увидел значения, не похожие на «Сейчас» из таблицы: значит, их уже кто-то поменял, такую строку не трогай.

## Для новых статей

Перед публикацией каждой следующей статьи проверь те же поля:
- Title не длиннее 60 символов, Description не длиннее 160;
- в «Соцсетях» свои заголовок, описание и картинка статьи, а не данные центра по умолчанию;
- в HEAD три строки hreflang, если у статьи есть версия на втором языке;
- на странице ровно один H1.
