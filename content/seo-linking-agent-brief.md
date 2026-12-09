# Задача для браузерного агента: перелинковка сайта algorithmdubai.com

Сайт на Тильде, проект **algorithmdubai.com**. Три задачи: добавить «Блог» в меню, поставить ссылки на страницы, на которые никто не ссылается, и добавить недостающие карточки в разделы блога. Тексты и код готовы, ничего не придумывай сам. После правок каждой страницы нажимай «Опубликовать».

Зачем: робот Google находит страницы по ссылкам. Сейчас блог виден только с трёх страниц, а на 5 страниц сайта не ведёт ни одной ссылки, поэтому Google считает их неважными и индексирует медленно.

## Чего не делать

- Не трогать «HTML-код для вставки внутрь head» в **настройках сайта**: там код конверсий Google Ads.
- Не удалять и не перемещать существующие блоки и пункты меню, не менять их тексты.
- Не менять страницы, которых нет в этом брифе.
- Не снимать страницы с публикации и не отправлять тестовые заявки.

## 1. Пункт «Блог» в меню

На каждой странице своя копия меню, поэтому правка делается на каждой странице отдельно. Меню — это первый блок страницы (тип ME, в коде блок 446).

1. Открой страницу в редакторе, открой у первого блока «Контент».
2. Добавь пункт меню и поставь его **перед** пунктом «Контакты» («Contacts»). Если «Контактов» нет, поставь новый пункт последним среди текстовых пунктов.
3. Текст и ссылка зависят от языка страницы, по таблице ниже.
4. Сохрани и опубликуй.

Если в меню уже есть пункт «Блог» / «Blog», ничего не делай.

**Русские страницы: текст `Блог`, ссылка `https://algorithmdubai.com/blog-ru`**

/about-center, /preparatory, /weekends, /holidays, /teen_camp, /5days, /courses, /events, /quests, /olympiad_ru_registration, /dia, /why_rus, /rus_in_dubai, /a-club_dubai, /intensives, /dubai_family_info_ru, /kak-vybrat-shkolu-v-dubae, /podgotovka-k-shkole-v-dubae, /zimnie-lagerya-v-dubae, /moskva-dubai-odna-shkola

**Английские страницы: текст `Blog`, ссылка `https://algorithmdubai.com/blog`**

/living-in-dubai-with-kids, /how-to-choose-a-school-in-dubai, /preparing-for-school-in-dubai, /winter-camps-dubai, /moscow-dubai-one-school

**Не трогать:** /, /ru, /blog, /blog-ru (там «Блог» уже есть), /russkiy-online и /online_dubai (у них отдельный дизайн меню).

## 2. Блок «Смотрите также» на страницах без входящих ссылок

На 4 страницы сейчас не ведёт ни одна ссылка: /teen_camp, /online_dubai, /rus_in_dubai, /why_rus. Ставим на них ссылки с соседних по теме страниц готовым блоком.

**Как вставить:**
1. Открой страницу из таблицы ниже в редакторе.
2. Найди блок с контактами или подвал (последние блоки страницы). Нажми «+» **над** ним и добавь блок **T123** (Другое → HTML-код).
3. Открой «Контент» нового блока, вставь код из нужного варианта (A, B, C или D) целиком. Сохрани.
4. Опубликуй страницу и проверь, что карточки видны и ссылки открываются.

| Страница | Вариант кода |
|---|---|
| /holidays | A: смена для подростков |
| /events | A: смена для подростков |
| /a-club_dubai | A: смена для подростков |
| /5days | B: онлайн-школа |
| /weekends | B: онлайн-школа |
| /russkiy-online | C: русский язык, три карточки |
| /dia | D: русский язык, две карточки |
| /courses | D: русский язык, две карточки |

Каждый вариант уже содержит стили. Копируй его целиком, от `<!--` до последнего `</div>`.

### Вариант A: смена для подростков

```html
<!-- Algorithm · Смотрите также: Teen Camp -->
<style>
.alg-see{font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;max-width:1160px;margin:0 auto;padding:48px 20px;box-sizing:border-box}
.alg-see *{box-sizing:border-box}
.alg-see h2{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:28px;font-weight:700;color:#1f1818;margin:0 0 24px}
.alg-see-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.alg-see a.card{display:block;background:#fff7f6;border:1px solid #ecdfe2;border-left:5px solid #9e2744;border-radius:16px;padding:22px 24px;text-decoration:none;color:#1f1818;transition:box-shadow .2s}
.alg-see a.card:hover{box-shadow:0 6px 20px rgba(158,39,68,.12)}
.alg-see .tag{font-size:13px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:#9e2744;margin:0 0 8px}
.alg-see .ttl{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:19px;font-weight:700;line-height:1.3;margin:0 0 8px}
.alg-see .txt{font-size:16px;line-height:1.5;color:#494949;margin:0 0 12px}
.alg-see .more{font-size:15px;font-weight:600;color:#9e2744}
</style>
<div class="alg-see">
<h2>Смотрите также</h2>
<div class="alg-see-grid">
<a class="card" href="https://algorithmdubai.com/teen_camp">
<p class="tag">Для подростков 11–15 лет</p>
<p class="ttl">Teen Camp: Media &amp; Content</p>
<p class="txt">Медиасмена 15–19 декабря: съёмка, монтаж, сторителлинг и блогинг. Занятия на английском языке.</p>
<p class="more">Подробнее о смене →</p>
</a>
</div>
</div>
```

### Вариант B: онлайн-школа

```html
<!-- Algorithm · Смотрите также: онлайн-школа -->
<style>
.alg-see{font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;max-width:1160px;margin:0 auto;padding:48px 20px;box-sizing:border-box}
.alg-see *{box-sizing:border-box}
.alg-see h2{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:28px;font-weight:700;color:#1f1818;margin:0 0 24px}
.alg-see-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.alg-see a.card{display:block;background:#fff7f6;border:1px solid #ecdfe2;border-left:5px solid #9e2744;border-radius:16px;padding:22px 24px;text-decoration:none;color:#1f1818;transition:box-shadow .2s}
.alg-see a.card:hover{box-shadow:0 6px 20px rgba(158,39,68,.12)}
.alg-see .tag{font-size:13px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:#9e2744;margin:0 0 8px}
.alg-see .ttl{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:19px;font-weight:700;line-height:1.3;margin:0 0 8px}
.alg-see .txt{font-size:16px;line-height:1.5;color:#494949;margin:0 0 12px}
.alg-see .more{font-size:15px;font-weight:600;color:#9e2744}
</style>
<div class="alg-see">
<h2>Смотрите также</h2>
<div class="alg-see-grid">
<a class="card" href="https://algorithmdubai.com/online_dubai">
<p class="tag">Онлайн-формат</p>
<p class="ttl">Онлайн-школа «Алгоритм»</p>
<p class="txt">Российская программа онлайн: живые уроки со штатными педагогами, классы до 15 человек и государственный аттестат.</p>
<p class="more">Подробнее об онлайн-школе →</p>
</a>
<a class="card" href="https://algorithmdubai.com/moskva-dubai-odna-shkola">
<p class="tag">Блог</p>
<p class="ttl">Москва — Дубай: одна школа без границ</p>
<p class="txt">Как переехать и продолжить учёбу по российской программе: прикрепление, аттестации в Дубае, очный, гибридный и онлайн-формат.</p>
<p class="more">Читать статью →</p>
</a>
</div>
</div>
```

### Вариант C: русский язык, три карточки (для /russkiy-online)

```html
<!-- Algorithm · Смотрите также: русский язык (3) -->
<style>
.alg-see{font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;max-width:1160px;margin:0 auto;padding:48px 20px;box-sizing:border-box}
.alg-see *{box-sizing:border-box}
.alg-see h2{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:28px;font-weight:700;color:#1f1818;margin:0 0 24px}
.alg-see-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.alg-see a.card{display:block;background:#fff7f6;border:1px solid #ecdfe2;border-left:5px solid #9e2744;border-radius:16px;padding:22px 24px;text-decoration:none;color:#1f1818;transition:box-shadow .2s}
.alg-see a.card:hover{box-shadow:0 6px 20px rgba(158,39,68,.12)}
.alg-see .tag{font-size:13px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:#9e2744;margin:0 0 8px}
.alg-see .ttl{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:19px;font-weight:700;line-height:1.3;margin:0 0 8px}
.alg-see .txt{font-size:16px;line-height:1.5;color:#494949;margin:0 0 12px}
.alg-see .more{font-size:15px;font-weight:600;color:#9e2744}
</style>
<div class="alg-see">
<h2>Полезно почитать</h2>
<div class="alg-see-grid">
<a class="card" href="https://algorithmdubai.com/why_rus">
<p class="tag">Блог</p>
<p class="ttl">Зачем ребёнку русский язык за границей</p>
<p class="txt">Мнения экспертов и опыт семей в Дубае.</p>
<p class="more">Читать статью →</p>
</a>
<a class="card" href="https://algorithmdubai.com/rus_in_dubai">
<p class="tag">Блог</p>
<p class="ttl">Русский язык для детей в Дубае</p>
<p class="txt">Онлайн-школа, репетитор или очный центр: чем отличаются форматы и как выбрать.</p>
<p class="more">Читать статью →</p>
</a>
<a class="card" href="https://algorithmdubai.com/online_dubai">
<p class="tag">Онлайн-формат</p>
<p class="ttl">Онлайн-школа «Алгоритм»</p>
<p class="txt">Полная российская программа онлайн с государственным аттестатом.</p>
<p class="more">Подробнее →</p>
</a>
</div>
</div>
```

### Вариант D: русский язык, две карточки (для /dia и /courses)

```html
<!-- Algorithm · Смотрите также: русский язык (2) -->
<style>
.alg-see{font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;max-width:1160px;margin:0 auto;padding:48px 20px;box-sizing:border-box}
.alg-see *{box-sizing:border-box}
.alg-see h2{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:28px;font-weight:700;color:#1f1818;margin:0 0 24px}
.alg-see-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.alg-see a.card{display:block;background:#fff7f6;border:1px solid #ecdfe2;border-left:5px solid #9e2744;border-radius:16px;padding:22px 24px;text-decoration:none;color:#1f1818;transition:box-shadow .2s}
.alg-see a.card:hover{box-shadow:0 6px 20px rgba(158,39,68,.12)}
.alg-see .tag{font-size:13px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:#9e2744;margin:0 0 8px}
.alg-see .ttl{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:19px;font-weight:700;line-height:1.3;margin:0 0 8px}
.alg-see .txt{font-size:16px;line-height:1.5;color:#494949;margin:0 0 12px}
.alg-see .more{font-size:15px;font-weight:600;color:#9e2744}
</style>
<div class="alg-see">
<h2>Полезно почитать</h2>
<div class="alg-see-grid">
<a class="card" href="https://algorithmdubai.com/why_rus">
<p class="tag">Блог</p>
<p class="ttl">Зачем ребёнку русский язык за границей</p>
<p class="txt">Мнения экспертов и опыт семей в Дубае.</p>
<p class="more">Читать статью →</p>
</a>
<a class="card" href="https://algorithmdubai.com/rus_in_dubai">
<p class="tag">Блог</p>
<p class="ttl">Русский язык для детей в Дубае</p>
<p class="txt">Онлайн-школа, репетитор или очный центр: чем отличаются форматы и как выбрать.</p>
<p class="more">Читать статью →</p>
</a>
</div>
</div>
```

## 3. Карточки в разделах блога

На хабе продублируй карточку существующей статьи и замени картинку, заголовок, текст и ссылку. Новые карточки ставь **после существующих**, в порядке таблицы. Если карточка с такой ссылкой уже есть, не дублируй.

**/blog-ru: не хватает 3 карточек**

| Заголовок | Текст | Картинка | Ссылка |
|---|---|---|---|
| Москва — Дубай: одна школа без границ | Как переехать и продолжить учёбу по российской программе: аттестации в Дубае, очный, гибридный и онлайн-формат | https://static.tildacdn.com/tila3564-3730-4166-b938-333865366166/moscow-dubai-one-sch.jpg | `https://algorithmdubai.com/moskva-dubai-odna-shkola` |
| Зачем ребёнку русский язык за границей | Мнения экспертов и опыт семей в Дубае | возьми первую фотографию со страницы /why_rus (не логотип) | `https://algorithmdubai.com/why_rus` |
| Русский язык для детей в Дубае | Онлайн-школа, репетитор или очный центр: чем отличаются форматы и как выбрать | возьми первую фотографию со страницы /rus_in_dubai (не логотип) | `https://algorithmdubai.com/rus_in_dubai` |

**/blog: не хватает 1 карточки**

| Заголовок | Текст | Картинка | Ссылка |
|---|---|---|---|
| Moscow to Dubai: One School, No Borders | How your child can keep the same Russian curriculum when moving to Dubai: attestation, in-person, hybrid or online | https://static.tildacdn.com/tila3234-6235-4232-b034-616261373830/moscow-dubai-one-sch.jpg | `https://algorithmdubai.com/moscow-dubai-one-school` |

## Проверка после публикации

1. На 3-4 случайных страницах из раздела 1 нажми «Блог» в меню: открывается /blog-ru или /blog, на мобильной версии пункт тоже виден.
2. На всех 8 страницах из раздела 2 блок «Смотрите также» стоит над контактами, все карточки кликаются и ведут на правильные страницы. На мобильном карточки идут в столбик.
3. На /blog-ru и /blog новые карточки видны и ведут на статьи.

## Отчёт

По каждой странице: сделано / не сделано и почему. Отдельно перечисли страницы, где меню устроено не так, как описано (например, нет пункта «Контакты» или нельзя добавить пункт), и что ты сделал.
