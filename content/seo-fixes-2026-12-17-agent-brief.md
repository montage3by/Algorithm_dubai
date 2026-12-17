# Задача для браузерного агента: SEO-правки algorithmdubai.com (17 декабря)

Сайт на Тильде, проект **algorithmdubai.com**. Шесть задач, идут по важности: делай по порядку, начиная с первой. Все тексты и код готовы, ничего не придумывай сам. После правок каждой страницы нажимай «Опубликовать».

## Чего не делать

- Не трогать «HTML-код для вставки внутрь head» в **настройках сайта**: там код конверсий Google Ads. Все правки head в этом брифе делаются в **настройках отдельной страницы**.
- Не удалять и не перемещать существующие блоки, не менять тексты на страницах, кроме описанных здесь.
- Не менять страницы, которых нет в этом брифе.
- Не снимать страницы с публикации и не отправлять тестовые заявки.

## 1. Срочно: неправильный canonical и hreflang в статьях про зимние каникулы

В двух новых статьях код в head скопирован со статьи «Москва – Дубай» и указывает на неё. Из-за этого Google может не проиндексировать статьи про каникулы.

**Где искать код:** «Настройки страницы» → «Ещё» → «HTML-код для вставки внутрь head». Если там пусто, проверь блоки T123 (HTML-код) на самой странице: найди тот, в котором есть `rel="canonical"` или `hreflang`.

### Страница /zimnie-kanikuly-v-dubae-s-detmi

Удали эти четыре строки (они ведут на «Москву – Дубай»):

```html
<link rel="canonical" href="https://algorithmdubai.com/moskva-dubai-odna-shkola">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/moskva-dubai-odna-shkola">
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/moscow-dubai-one-school">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/moscow-dubai-one-school">
```

На их место вставь эти три строки:

```html
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/zimnie-kanikuly-v-dubae-s-detmi">
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/winter-break-dubai-with-kids">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/winter-break-dubai-with-kids">
```

Строку canonical на саму себя (`/zimnie-kanikuly-v-dubae-s-detmi`) Тильда ставит сама, вручную её не добавляй.

### Страница /winter-break-dubai-with-kids

Удали эти четыре строки:

```html
<link rel="canonical" href="https://algorithmdubai.com/moscow-dubai-one-school">
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/moscow-dubai-one-school">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/moskva-dubai-odna-shkola">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/moscow-dubai-one-school">
```

На их место вставь:

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/winter-break-dubai-with-kids">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/zimnie-kanikuly-v-dubae-s-detmi">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/winter-break-dubai-with-kids">
```

Если в коде есть разметка Schema (`application/ld+json`) с адресами `moskva-dubai-odna-shkola` или `moscow-dubai-one-school`, не правь её, а перечисли эти места в отчёте.

## 2. Лишний canonical в шести статьях

На этих страницах canonical стоит два раза с одинаковым адресом: один ставит Тильда, второй добавлен вручную. Вредной ошибки нет, но лишний тег надо убрать.

/how-to-choose-a-school-in-dubai, /preparing-for-school-in-dubai, /zimnie-lagerya-v-dubae, /winter-camps-dubai, /moskva-dubai-odna-shkola, /moscow-dubai-one-school

На каждой странице в том же коде head (или в блоке T123) удали **только** строку `<link rel="canonical" href="...">`. Строки `hreflang` не трогай.

## 3. Перелинковка: выполнить бриф от 9 декабря

Возьми файл `content/seo-linking-agent-brief.md` и выполни его целиком: пункт «Блог» в меню, блоки «Смотрите также», карточки в разделах блога. Сейчас из него ничего не внедрено.

К нему добавь две вещи.

**3.1. Пункт «Блог» в меню** поставь также на две новые статьи:
- /zimnie-kanikuly-v-dubae-s-detmi: текст `Блог`, ссылка `https://algorithmdubai.com/blog-ru`
- /winter-break-dubai-with-kids: текст `Blog`, ссылка `https://algorithmdubai.com/blog`

**3.2. Карточки статей про каникулы в разделах блога.** Добавь их по тем же правилам, что карточки в разделе 3 того брифа. Ставь эти карточки **первыми**, перед остальными: каникулы идут сейчас.

| Раздел | Заголовок | Текст | Картинка | Ссылка |
|---|---|---|---|---|
| /blog-ru | Зимние каникулы в Дубае с детьми: три недели, которые запомнятся | Куда пойти с ребёнком, как сохранить режим и русский язык и лагерь «Зимний экспресс» | https://static.tildacdn.com/tila6235-6232-4133-b137-626665653438/winter-break-dubai-o.jpg | `https://algorithmdubai.com/zimnie-kanikuly-v-dubae-s-detmi` |
| /blog | Things to Do with Kids in Dubai This Winter Break | Where to go, how to keep a routine and Russian alive, and the Winter Express camp | https://static.tildacdn.com/tila3031-3661-4031-b866-656162353638/winter-break-dubai-o.jpg | `https://algorithmdubai.com/winter-break-dubai-with-kids` |

## 4. Описания страниц (meta description)

«Настройки страницы» → «Описание». Замени текст целиком.

| Страница | Новое описание |
|---|---|
| /blog | `Guides for parents in Dubai: choosing a school or nursery, KHDA ratings, assessments, bilingual kids, winter break and activities. By Algorithm Center.` |
| /online-2smena | `Вторая смена для заочного отделения «Алгоритма»: онлайн-занятия с педагогом в группах до 10 детей, 1–4 класс, 3 дня в неделю. Скидка 50%, старт 11 января.` |

## 5. Превью при репосте (og) на главной и в блоге

Сейчас у трёх страниц в соцсетях и мессенджерах показывается шаблонное «Center Algorithm Dubai». «Настройки страницы» → «Facebook и соцсети» (раздел про соцсети, может называться «Для соцсетей»). Заполни заголовок и описание по таблице. Картинку не меняй.

| Страница | Заголовок для соцсетей | Описание для соцсетей |
|---|---|---|
| / | `Algorithm Training Center Dubai — Russian & English programs` | `Educational center in Dubai for children from 5.5 years: school preparation, Russian curriculum, language courses, creative clubs and holiday camps.` |
| /blog | `Parenting in Dubai Blog: Schools & Kids | Algorithm` | `Guides for parents in Dubai: choosing a school or nursery, KHDA ratings, assessments, bilingual kids, winter break and activities. By Algorithm Center.` |
| /blog-ru | `Блог для родителей в Дубае: школы, сады, дети | Алгоритм` | `Полезные гиды для родителей в Дубае: как выбрать школу и детский сад, рейтинг KHDA, вступительные тесты, билингвизм, каникулы и кружки. От центра «Алгоритм».` |

## 6. Язык английских страниц

У английских страниц в коде стоит `lang="ru"`. Посмотри в «Настройках страницы» (обычно раздел «Ещё»), есть ли поле «Язык страницы». Если поле есть, поставь **English** на этих страницах:

/blog, /living-in-dubai-with-kids, /how-to-choose-a-school-in-dubai, /preparing-for-school-in-dubai, /winter-camps-dubai, /moscow-dubai-one-school, /winter-break-dubai-with-kids

Если такого поля в настройках страницы нет, ничего не меняй (язык всего сайта не трогай) и напиши об этом в отчёте.

## Проверка после публикации

1. Открой /zimnie-kanikuly-v-dubae-s-detmi и /winter-break-dubai-with-kids, затем «Просмотр кода страницы» (Ctrl+U). Поиском найди `canonical`: тег один, адрес совпадает с адресом страницы. Найди `hreflang`: три строки, ведут на пару статей про каникулы, а не на «Москву – Дубай».
2. На шести страницах из раздела 2 `canonical` встречается в коде один раз.
3. На /blog-ru и /blog карточка статьи про каникулы стоит первой и открывает статью.
4. Проверь превью главной в любом отладчике ссылок (например, Facebook Sharing Debugger: developers.facebook.com/tools/debug) или отправь ссылку себе в мессенджер. Должен показываться новый заголовок.

## Отчёт

По каждому разделу 1–6: сделано или не сделано и почему. Отдельно перечисли:
- где нашёлся код head у статей про каникулы (настройки страницы или блок T123);
- места в разметке Schema с адресами «Москвы – Дубай», если нашлись;
- есть ли поле языка в настройках страницы.
