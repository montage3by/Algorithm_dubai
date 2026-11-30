# Задача для браузерного агента: опубликовать статью о зимних лагерях на 2 языках

## Кто ты и что делаешь

Ты работаешь в Тильде в проекте сайта **algorithmdubai.com** (образовательный центр «Алгоритм» в Дубае). Нужно опубликовать одну статью в двух версиях: русскую в русском блоге и английскую в английском. Тексты, вёрстка, SEO-настройки, разметка schema.org и скрипт форм уже готовы, ниже полный код. Твоя работа: создать страницы копированием, заменить заголовок и код, заполнить настройки, опубликовать, добавить карточки в блоги и проверить.

Статья срочная: зимние каникулы в школах Дубая начинаются 14 декабря, спрос на запрос «winter camp dubai» пиковый именно сейчас.

**Порядок:** сначала русская версия, потом английская, потом hreflang на обеих.

## Шаблоны

- Русская статья-образец: **https://algorithmdubai.com/kak-vybrat-shkolu-v-dubae**
- Английская статья-образец: **https://algorithmdubai.com/how-to-choose-a-school-in-dubai**

На каждой странице-образце сверху вниз: меню → блок T123 с заголовком H1 (класс `alg-h1`) → блок T123 с текстом статьи → формы и попапы → FAQ центра, контакты, подвал.

## Пошагово для каждой версии

1. В проекте Тильды найди страницу-образец из карточки ниже и сделай её **копию** (Дублировать страницу). Работай только с копией.
2. **Блок с H1** (первый блок T123 после меню, в коде есть `<h1 class="alg-h1">`): открой «Контент» и замени текст **внутри тега h1** на H1 из карточки. Остальной код блока не трогай. Если удобнее, замени содержимое блока целиком кодом «Блок H1» из карточки.
3. **Блок со статьёй** (большой T123 с кодом статьи): открой «Контент», **полностью удали** старый код и вставь код статьи из карточки целиком, от первой строки `<!--` до последней `</script>`. Сохрани.
4. **Настройки страницы → Главное:** название страницы, адрес, title и description из карточки.
5. **Настройки страницы → Соцсети:** заголовок и описание из карточки; картинку скачай по ссылке и загрузи.
6. **Настройки страницы → SEO:** индексация разрешена.
7. **Настройки страницы → Дополнительно → HTML-код для вставки внутрь HEAD:** удали скопированные с образца строки `canonical`, `hreflang` и `og:locale`, вставь код «HEAD» из карточки. Остальное в поле не трогай.
8. **Формы для CRM:** в попапе записи, попапе пробного урока и красной форме задай скрытые поля `formname` и `programs` из карточки. Если поле не находится, не создавай новое: скрипт в коде статьи переименует формы сам. Отметь это в отчёте.
9. **Опубликуй** страницу.
10. На хабе блога (/blog-ru для русской, /blog для английской) продублируй карточку последней статьи и замени картинку, заголовок, текст и ссылку кнопки на данные из карточки. Карточку поставь **первой**. Опубликуй хаб.

## Чего не делать

- Не менять страницы-образцы и другие страницы, кроме хабов /blog и /blog-ru.
- Не редактировать текст внутри кода статьи: он вычитан и проверен.
- Не трогать «HTML-код для вставки внутрь head» в **настройках сайта** (там стоит код конверсий Google Ads).
- Не менять получателей данных у форм.
- Не отправлять тестовые заявки.

## Проверка после публикации

- Обе страницы открываются, H1 правильный и на странице один.
- Видны картинки, таблицы, карточки типов лагерей, оглавление, раскрывающийся FAQ.
- Кнопка «Смотреть программу лагеря» в русской версии ведёт на /holidays, кнопки «Записаться на консультацию» / «Book a consultation» и «Ask about the camp» открывают попап записи.
- Переключатель языка в меню ведёт на вторую версию статьи (En → английская, RU → русская).
- В исходном коде есть title и description из карточки и строки `hreflang="ru"` и `hreflang="en"`.
- Карточки видны первыми на /blog-ru и /blog.

---

## Версия 1 (RU). Зимние лагеря в Дубае

| Поле | Значение |
|---|---|
| Страница-образец для копии | https://algorithmdubai.com/kak-vybrat-shkolu-v-dubae |
| Название страницы в Тильде | Блог RU: Зимние лагеря в Дубае |
| Адрес страницы | `zimnie-lagerya-v-dubae` |
| H1 | Зимние каникулы в Дубае с детьми: как выбрать лагерь в 2026 году |
| Title (58 симв.) | `Зимние лагеря в Дубае 2026: как выбрать лагерь для ребёнка` |
| Description (152 симв.) | `Даты зимних каникул в школах Дубая 2026-27, виды детских лагерей, 8 критериев выбора и как сравнивать цены. Плюс лагерь «Зимний экспресс» в «Алгоритме».` |
| Соцсети: заголовок | Зимние каникулы в Дубае: как выбрать детский лагерь |
| Соцсети: описание | Даты каникул, виды лагерей, чек-лист выбора и вопросы при записи. Гид от центра «Алгоритм». |
| Картинка для соцсетей | https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp |
| formname и programs, попап записи | `Блог ру лагерь: подбор программы` |
| formname и programs, попап пробного урока | `Блог ру лагерь: пробный урок` |
| formname и programs, красная форма | `Блог ру лагерь: консультация и диа` |
| Карточка на /blog-ru: заголовок | Зимние лагеря в Дубае |
| Карточка на /blog-ru: текст | Даты каникул 2026-27, виды лагерей и как выбрать лагерь для ребёнка |
| Карточка на /blog-ru: картинка | https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp |
| Карточка на /blog-ru: ссылка | `https://algorithmdubai.com/zimnie-lagerya-v-dubae` |
| Вторая языковая версия | https://algorithmdubai.com/winter-camps-dubai |

### Блок H1

```html
<!-- Algorithm Dubai · blog article H1 (separate block above the article) -->
<style>
.alg-h1wrap{max-width:820px;margin:0 auto;padding:40px 20px 0;box-sizing:border-box}
.alg-h1{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:42px;font-weight:700;line-height:1.2;color:#1f1818;margin:0}
@media (max-width:640px){.alg-h1wrap{padding:28px 16px 4px}.alg-h1{font-size:28px}}
.t-rec:has(.alg-h1wrap)+.t-rec{padding-top:0 !important}
</style>
<div class="alg-h1wrap"><h1 class="alg-h1">Зимние каникулы в Дубае с детьми: как выбрать лагерь в 2026 году</h1></div>
```

### HEAD (Настройки страницы → Дополнительно)

```html
<link rel="canonical" href="https://algorithmdubai.com/zimnie-lagerya-v-dubae">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/zimnie-lagerya-v-dubae">
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/winter-camps-dubai">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/winter-camps-dubai">
<meta property="og:locale" content="ru_RU">
```

### Код статьи (блок T123, вставить целиком)

```html
<!-- Algorithm Dubai · Зимние лагеря в Дубае (RU) · T123 HTML block on /zimnie-lagerya-v-dubae -->
<style>
.alg-art{--brand:#9e2744;--coral:#e1625c;--pink:#fee5e4;--ink:#1f1818;--grey:#494949;--line:#ecdfe2;
 font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;color:var(--ink);font-size:18px;line-height:1.65;
 max-width:820px;margin:0 auto;padding:8px 20px 72px;box-sizing:border-box}
.alg-art *{box-sizing:border-box}
.alg-art h2,.alg-art h3{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;color:var(--ink);line-height:1.25}
.alg-art h2{font-size:32px;font-weight:700;margin:64px 0 18px;padding-top:24px;border-top:2px solid var(--pink);scroll-margin-top:90px}
.alg-art h3{font-size:22px;font-weight:700;margin:36px 0 10px}
.alg-art p{margin:0 0 16px}
.alg-art a{color:var(--brand);text-decoration:underline;text-underline-offset:3px}
.alg-art a:hover{color:var(--coral)}
.alg-art ul,.alg-art ol{margin:0 0 18px;padding-left:24px}
.alg-art li{margin-bottom:6px}
.alg-art ul li::marker{color:var(--brand)}
.alg-art ol li::marker{color:var(--brand);font-weight:700}
.alg-byline{font-size:15px;color:var(--grey);margin:0 0 24px;line-height:2}
.alg-byline span{background:var(--pink);color:var(--brand);border-radius:999px;padding:3px 12px;font-weight:600;margin-right:10px}
.alg-lead{font-size:20px;color:var(--ink)}
.alg-toc{background:#fff7f6;border:1px solid var(--line);border-radius:20px;padding:24px 28px;margin:28px 0 8px}
.alg-toc b{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:14px;letter-spacing:.08em;text-transform:uppercase;color:var(--brand);margin-bottom:12px}
.alg-toc ol{columns:2;column-gap:32px;margin:0;padding-left:22px}
.alg-toc a{text-decoration:none;color:var(--ink)}
.alg-toc a:hover{color:var(--brand)}
.alg-note{background:var(--pink);border-left:5px solid var(--brand);border-radius:14px;padding:18px 22px;margin:22px 0}
.alg-note p:last-child{margin:0}
.alg-promo{background:var(--brand);color:#fff;border-radius:20px;padding:26px 28px;margin:30px 0}
.alg-promo p{margin:0 0 14px}
.alg-promo a{color:#fff}
.alg-promo .alg-btn{background:#fff;color:var(--brand)!important}
.alg-btn{display:inline-block;background:var(--brand);color:#fff!important;text-decoration:none!important;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600;font-size:16px;border-radius:12px;padding:13px 26px;transition:opacity .2s}
.alg-btn:hover{opacity:.88}
.alg-cards{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin:18px 0 22px}
.alg-card{border:1px solid var(--line);border-radius:16px;padding:18px 20px;background:#fff;font-size:16px;line-height:1.55}
.alg-card a{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:700;font-size:17px;text-decoration:none;margin-bottom:6px;color:var(--ink)}
.alg-card a:hover{color:var(--brand)}
.alg-card a::after{content:" ↗";color:var(--brand);font-weight:400}
.alg-art .alg-steps{list-style:none;padding:0;counter-reset:s}
.alg-steps li{counter-increment:s;position:relative;padding:4px 0 10px 52px;margin:0}
.alg-steps li::before{content:counter(s);position:absolute;left:0;top:0;width:36px;height:36px;border-radius:50%;background:var(--brand);color:#fff;font-weight:700;display:flex;align-items:center;justify-content:center;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif}
.alg-table{width:100%;border-collapse:separate;border-spacing:0;margin:18px 0 24px;font-size:16px;border:1px solid var(--line);border-radius:14px;overflow:hidden}
.alg-table th{background:var(--brand);color:#fff;text-align:left;padding:12px 14px;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600}
.alg-table td{padding:12px 14px;border-top:1px solid var(--line);vertical-align:top}
.alg-table tr:nth-child(even) td{background:#fff7f6}
.alg-faq details{border:1px solid var(--line);border-radius:14px;margin:0 0 10px;background:#fff}
.alg-faq summary{cursor:pointer;list-style:none;padding:16px 52px 16px 20px;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600;font-size:17px;position:relative}
.alg-faq summary::-webkit-details-marker{display:none}
.alg-faq summary::after{content:"+";position:absolute;right:20px;top:50%;transform:translateY(-50%);font-size:26px;color:var(--brand);font-weight:400}
.alg-faq details[open] summary::after{content:"–"}
.alg-faq details p{padding:0 20px 16px;margin:0}
.alg-sources{font-size:15px;color:var(--grey)}
.alg-final{text-align:center;background:#fff7f6;border-radius:20px;padding:34px 24px;margin-top:48px}
.alg-final p{font-size:19px;margin-bottom:18px}
.alg-fig{margin:26px 0 30px}
.alg-fig img{display:block;width:100%;height:auto;aspect-ratio:16/9;object-fit:cover;border-radius:20px}
.alg-fig figcaption{font-size:14px;color:var(--grey);margin-top:10px;text-align:center}
.alg-duo{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.alg-duo img{aspect-ratio:4/3}
.alg-duo figcaption{grid-column:1/-1;margin-top:0}
.alg-tl{display:flex;gap:0;margin:26px 0 30px;position:relative}
.alg-tl-item{flex:1;position:relative;padding:44px 10px 0;text-align:center;font-size:15px;line-height:1.45}
.alg-tl-item::before{content:"";position:absolute;top:15px;left:0;right:0;height:3px;background:var(--pink)}
.alg-tl-item:first-child::before{left:50%}.alg-tl-item:last-child::before{right:50%}
.alg-tl-item::after{content:"";position:absolute;top:6px;left:50%;transform:translateX(-50%);width:21px;height:21px;border-radius:50%;background:var(--brand);box-shadow:0 0 0 5px #fff}
.alg-tl-item b{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;color:var(--brand);font-size:16px;margin-bottom:4px}
.alg-ages{display:flex;align-items:flex-end;gap:12px;margin:24px 0 30px;height:300px}
.alg-age{flex:1;border-radius:16px 16px 6px 6px;background:var(--pink);padding:14px 12px;display:flex;flex-direction:column;justify-content:flex-start;font-size:14px;line-height:1.4}
.alg-age b{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:17px;color:var(--brand);margin-bottom:4px}
.alg-age:nth-child(1){height:52%}.alg-age:nth-child(2){height:68%}.alg-age:nth-child(3){height:84%}
.alg-age:nth-child(4){height:100%;background:var(--brand);color:#fff}.alg-age:nth-child(4) b{color:#fff}
.alg-khda{display:grid;grid-template-columns:repeat(6,1fr);gap:6px;margin:20px 0 8px}
.alg-khda div{border-radius:10px;padding:14px 6px;text-align:center;color:#fff;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600;font-size:14px;line-height:1.25}
.alg-khda-cap{display:flex;justify-content:space-between;font-size:13px;color:var(--grey);margin-bottom:26px}
@media (max-width:640px){
 .alg-art{font-size:16px;padding:0 16px 56px}
 .alg-lead{font-size:18px}
 .alg-art h2{font-size:25px;margin-top:48px}
 .alg-art h3{font-size:19px}
 .alg-toc{padding:20px}
 .alg-toc ol{columns:1}
 .alg-cards{grid-template-columns:1fr}
 .alg-table{font-size:14px}
 .alg-table th,.alg-table td{padding:10px}
 .alg-tl{flex-direction:column;gap:0}
 .alg-tl-item{text-align:left;padding:0 0 18px 40px}
 .alg-tl-item::before{top:0;bottom:0;left:10px;right:auto;width:3px;height:auto}
 .alg-tl-item:first-child::before{left:10px;top:12px}.alg-tl-item:last-child::before{right:auto;bottom:auto;height:12px}
 .alg-tl-item::after{top:2px;left:0;transform:none}
 .alg-ages{height:auto;flex-direction:column;align-items:stretch}
 .alg-age{height:auto!important;border-radius:14px}
 .alg-khda{grid-template-columns:repeat(3,1fr)}
 .alg-fig img{border-radius:14px}
 .alg-duo{gap:8px}
}
.alg-card b{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:700;font-size:17px;color:var(--brand);margin-bottom:8px}
.alg-card ul{margin:0;padding-left:20px}
.alg-card li{margin-bottom:4px}
</style>

<article class="alg-art" lang="ru" itemscope itemtype="https://schema.org/Article">
<meta itemprop="headline" content="Зимние каникулы в Дубае с детьми: как выбрать лагерь в 2026 году">

<p class="alg-byline"><span>Гид для родителей</span> Команда центра «Алгоритм» · Обновлено <time datetime="2026-11-30">30 ноября 2026</time></p>

<p class="alg-lead">Зимние каникулы в школах Дубая длятся три недели, и многие родители в это время работают. Вопрос «куда деть ребёнка» решают по-разному: поездка домой, бабушки, няня или дневной лагерь. Лагерь выбирают чаще других, но лагерей в городе десятки, и отличаются они сильнее, чем кажется по рекламе.</p>

<p>Ниже: когда каникулы в 2026-27 учебном году, какие бывают лагеря и на что смотреть, чтобы ребёнку было интересно, а вам удобно.</p>

<figure class="alg-fig"><img src="https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp" alt="Дети с бейджами на прогулке в парке Дубая" width="800" height="600"><figcaption>Хороший лагерь сочетает занятия, движение и выезды</figcaption></figure>

<nav class="alg-toc" aria-label="Содержание">
<b>Содержание</b>
<ol>
<li><a href="#dates">Даты зимних каникул</a></li>
<li><a href="#types">Какие бывают лагеря</a></li>
<li><a href="#checklist">Как выбрать: 8 критериев</a></li>
<li><a href="#questions">Что спросить при записи</a></li>
<li><a href="#budget">Как считать стоимость</a></li>
<li><a href="#prepare">Как подготовить ребёнка</a></li>
<li><a href="#algorithm">Зимний лагерь в «Алгоритме»</a></li>
<li><a href="#faq">Частые вопросы</a></li>
</ol>
</nav>

<h2 id="dates">Когда зимние каникулы в Дубае в 2026 году</h2>
<p>По академическому календарю KHDA зимние каникулы во всех частных школах Дубая начинаются <b>в понедельник, 14 декабря 2026 года</b>. Последний учебный день перед ними пятница, 11 декабря. В школу дети возвращаются <b>в понедельник, 4 января 2027 года</b>. Даты одинаковые для школ со стартом года в сентябре и в апреле.</p>

<table class="alg-table">
<thead><tr><th>Что</th><th>Дата</th></tr></thead>
<tbody>
<tr><td>Последний учебный день</td><td>Пятница, 11 декабря 2026</td></tr>
<tr><td>Каникулы</td><td>С 14 декабря 2026 по 3 января 2027</td></tr>
<tr><td>Первый учебный день</td><td>Понедельник, 4 января 2027</td></tr>
</tbody>
</table>

<div class="alg-note">
<p>Отдельные международные школы могут немного сдвигать даты в своём календаре. Перед бронированием лагеря сверьтесь с календарём своей школы.</p>
</div>

<p>Лагеря обычно открываются с первого дня каникул. Самые популярные недели, с 14 по 25 декабря, разбирают раньше всего, а неделя между Рождеством и Новым годом бывает короче из-за праздников.</p>

<h2 id="types">Какие бывают детские лагеря в Дубае</h2>
<p>Почти все лагеря в Дубае дневные: ребёнка привозят утром и забирают днём или ближе к вечеру. По содержанию их можно разделить на несколько типов.</p>

<div class="alg-cards">
<div class="alg-card"><b>Спортивные</b><ul><li>Футбол, плавание, гимнастика, теннис, мультиспорт.</li><li>Подходят активным детям.</li><li>Часто проходят на улице, а это важно учитывать даже зимой.</li></ul></div>
<div class="alg-card"><b>Творческие и STEM</b><ul><li>Робототехника, наука, программирование, рисование, театр, кулинария.</li><li>Дети что-то создают и уносят домой результат.</li></ul></div>
<div class="alg-card"><b>Языковые</b><ul><li>Занятия и игры на английском, русском или другом языке.</li><li>Полезны, если язык нужно подтянуть или не дать ему «уснуть» за каникулы.</li></ul></div>
<div class="alg-card"><b>Комбинированные</b><ul><li>Мастер-классы, язык, движение и выезды в одном дне.</li><li>Хороший вариант для детей 5-10 лет, которым трудно весь день заниматься чем-то одним.</li></ul></div>
</div>

<h2 id="checklist">Как выбрать лагерь: 8 критериев</h2>
<ol class="alg-steps">
<li><b>Возраст и группы.</b> Узнайте, делят ли детей по возрасту. Шестилетке и десятилетнему нужны разные задания, и в общей группе кто-то из них заскучает.</li>
<li><b>Язык лагеря.</b> Если ребёнок пока плохо говорит по-английски, полностью англоязычный лагерь может стать стрессом. Если цель, наоборот, подтянуть язык, выбирайте лагерь, где на нём идут все занятия, а не один урок в день.</li>
<li><b>Программа по дням.</b> Хороший лагерь присылает расписание заранее. Если на вопрос «что дети будут делать во вторник» отвечают общими словами, это повод насторожиться.</li>
<li><b>Баланс нагрузки.</b> Обратите внимание, чередуются ли занятия, движение и отдых. Шесть часов подряд за столом в каникулы утомят любого ребёнка.</li>
<li><b>Часы работы и дорога.</b> Сравните время начала и окончания со своим рабочим днём. Узнайте, есть ли ранний приём или продлёнка. Учитывайте пробки: лагерь в 40 минутах от дома съест почти два часа в день.</li>
<li><b>Кто работает с детьми.</b> Спросите, кто ведёт занятия: педагоги, вожатые или студенты, сколько детей приходится на одного взрослого.</li>
<li><b>Выезды.</b> Экскурсии разнообразят смену, но уточните, как дети добираются, кто их сопровождает и входит ли выезд в стоимость.</li>
<li><b>Гибкость.</b> Можно ли купить отдельные дни или только неделю целиком, есть ли пробный день, что будет с оплатой, если ребёнок заболеет.</li>
</ol>

<figure class="alg-fig"><img src="https://algorithmdubai-production.up.railway.app/blog-images/girl-drawing-at-desk.webp" alt="Девочка рисует за столом во время творческого занятия" width="960" height="540" loading="lazy"><figcaption>В творческих мастерских ребёнок уносит домой собственную работу</figcaption></figure>

<h2 id="questions">Что спросить у лагеря при записи</h2>
<ul>
<li>Сколько детей в группе и сколько взрослых с ними?</li>
<li>Как устроено питание: свой ланчбокс или горячий обед, и сколько он стоит?</li>
<li>Что нужно взять с собой каждый день?</li>
<li>Как родителям сообщают о том, как прошёл день?</li>
<li>Кто может забирать ребёнка и как это подтверждается?</li>
<li>Какие условия отмены и переноса?</li>
<li>Входит ли VAT в указанную цену?</li>
</ul>

<h2 id="budget">Как считать стоимость</h2>
<p>Цены лагерей сложно сравнивать напрямую: одни указывают стоимость дня, другие недели, третьи всей смены. Чтобы сравнение было честным:</p>
<ul>
<li><b>Переведите всё в цену одного дня</b> и учтите часы работы: день с 8:00 до 13:00 и день с 10:00 до 16:00 стоят по-разному не просто так.</li>
<li><b>Проверьте, включён ли VAT 5%.</b> В одних лагерях его указывают сразу, в других добавляют при оплате.</li>
<li><b>Добавьте то, что оплачивается отдельно:</b> питание, экскурсии, материалы, трансфер.</li>
<li><b>Спросите о скидках:</b> за раннюю оплату, за несколько недель, за второго ребёнка.</li>
</ul>

<h2 id="prepare">Как подготовить ребёнка к лагерю</h2>
<ol>
<li><b>Расскажите заранее,</b> что его ждёт: покажите фото, программу, назовите имена педагогов, если они известны.</li>
<li><b>Начните с короткого формата,</b> если ребёнок впервые в лагере: пробный день или неделя вместо всей смены сразу.</li>
<li><b>Соберите удобную одежду</b> и подпишите вещи, бутылку для воды и ланчбокс.</li>
<li><b>Договоритесь о дороге</b> заранее, чтобы утро не превращалось в спешку.</li>
<li><b>Спрашивайте вечером не «как дела», а что именно он сегодня делал.</b> Так проще понять, нравится ли ему лагерь.</li>
</ol>

<div class="alg-promo">
<p>Ищете зимний лагерь на русском языке для ребёнка 5,5-10 лет? «Зимний экспресс» в «Алгоритме» работает с 14 по 31 декабря, можно купить неделю или отдельные дни.</p>
<a class="alg-btn" href="https://algorithmdubai.com/holidays">Смотреть программу лагеря</a>
</div>

<h2 id="algorithm">Зимний лагерь «Зимний экспресс» в «Алгоритме»</h2>
<p>Лагерь для детей <b>от 5,5 до 10 лет</b> проходит в центре «Алгоритм» в Knowledge Village (block 2B, office G20). Смена совпадает с каникулами: <b>с 14 по 31 декабря 2026 года</b>, с 10:00 до 16:00.</p>

<figure class="alg-fig"><img src="https://algorithmdubai-production.up.railway.app/blog-images/cooking-class-boy-decorating-donuts.webp" alt="Мальчик украшает пончики шоколадом и посыпкой на мастер-классе" width="800" height="600" loading="lazy"><figcaption>Мастер-классы занимают два часа каждого дня</figcaption></figure>

<h3>Как устроен день</h3>
<ul>
<li>2 часа тематических мастер-классов: творческие, научные и инженерные мастерские;</li>
<li>1 час русского языка в теме лагеря: чтение, развитие речи, языковые игры, творческое письмо;</li>
<li>интеллектуальные игры, викторины и квесты;</li>
<li>подвижные игры, эстафеты и командные задания;</li>
<li>перерывы на питание и отдых.</li>
</ul>

<h3>Три недели, три темы</h3>
<table class="alg-table">
<thead><tr><th>Неделя</th><th>Тема</th><th>Что в программе</th></tr></thead>
<tbody>
<tr><td><b>1</b></td><td>«Зимнее путешествие: от снежинок до сказок»</td><td>Арт-мастерские, архитектурная мастерская «Снежный город», театральная студия, викторины о зиме, поездка на новогоднюю ёлку</td></tr>
<tr><td><b>2</b></td><td>«Мир открытий и изобретений»</td><td>Научная лаборатория, инженерное бюро, полярная исследовательская станция, мастерская изобретателей, интеллектуальные миссии</td></tr>
<tr><td><b>3</b></td><td>«Большая зимняя экспедиция»</td><td>Мультстудия, музыкальная мастерская, зимняя олимпиада, приключенческий квест, финальный праздник с презентацией проектов</td></tr>
</tbody>
</table>

<h3>Стоимость (с VAT)</h3>
<table class="alg-table">
<thead><tr><th>Формат</th><th>Цена</th></tr></thead>
<tbody>
<tr><td>Неделя (14-25 декабря)</td><td>1 449 AED</td></tr>
<tr><td>Короткая неделя (28-31 декабря)</td><td>1 155 AED</td></tr>
<tr><td>Один день</td><td>325,50 AED</td></tr>
<tr><td>День с поездкой</td><td>420 AED</td></tr>
</tbody>
</table>
<p>Есть опция горячего питания, скидка 5% при покупке от двух недель и скидка для братьев и сестёр. Актуальные условия и запись на странице <a href="https://algorithmdubai.com/holidays">лагеря</a>.</p>

<h2 id="faq">Частые вопросы</h2>
<div class="alg-faq">
<details><summary>Когда зимние каникулы в школах Дубая в 2026 году?</summary><p>По календарю KHDA с 14 декабря 2026 по 3 января 2027 года. Последний учебный день 11 декабря, в школу дети возвращаются 4 января 2027 года.</p></details>
<details><summary>С какого возраста берут в дневные лагеря?</summary><p>Зависит от лагеря: многие принимают детей с 4-5 лет. В «Зимний экспресс» «Алгоритма» берут детей от 5,5 до 10 лет.</p></details>
<details><summary>Можно ли купить не всю смену, а отдельные дни?</summary><p>Во многих лагерях можно. В «Алгоритме» есть неделя, короткая неделя, отдельный день и день с поездкой.</p></details>
<details><summary>Есть ли в Дубае лагеря на русском языке?</summary><p>Есть, но их немного. «Зимний экспресс» в «Алгоритме» проходит на русском языке, а один час в день отдан занятиям русским в теме лагеря.</p></details>
<details><summary>Что дать ребёнку с собой в лагерь?</summary><p>Удобную одежду, бутылку для воды, перекус или ланчбокс, если питание не заказано, и запасную футболку. Подпишите все вещи.</p></details>
<details><summary>Когда бронировать лагерь на зимние каникулы?</summary><p>Чем раньше, тем лучше: группы в популярных лагерях ограничены, а первые две недели каникул заполняются быстрее всего.</p></details>
</div>

<h2 id="sources">Источники</h2>
<div class="alg-sources">
<ul>
<li><a href="https://web.khda.gov.ae/en/resources/academic-calendar-dubai-private-schools?utm_source=algorithmdubai&utm_medium=referral&utm_campaign=blog_camp" target="_blank" rel="noopener">KHDA</a>: академический календарь частных школ Дубая;</li>
<li><a href="https://gulfnews.com/living-in-uae/education/uae-school-winter-break-2026-2027-calendar-1.500733406?utm_source=algorithmdubai&utm_medium=referral&utm_campaign=blog_camp" target="_blank" rel="noopener">Gulf News</a>: даты зимних каникул 2026-27.</li>
</ul>
</div>

<div class="alg-final">
<p>Образовательный центр «Алгоритм» в Дубае: лагеря на каникулах, подготовка к школе, российская программа и курсы для детей.</p>
<a class="alg-btn" href="#reg">Записаться на консультацию</a>
</div>
</article>

<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Article",
   "headline": "Зимние каникулы в Дубае с детьми: как выбрать лагерь в 2026 году",
   "description": "Даты зимних каникул в школах Дубая 2026-27, виды детских лагерей, 8 критериев выбора, вопросы при записи и как сравнивать цены. Плюс лагерь «Зимний экспресс» в «Алгоритме».",
   "inLanguage": "ru",
   "datePublished": "2026-11-30",
   "dateModified": "2026-11-30",
   "mainEntityOfPage": "https://algorithmdubai.com/zimnie-lagerya-v-dubae",
   "image": "https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp",
   "author": {
    "@type": "Organization",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   },
   "publisher": {
    "@type": "Organization",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   }
  },
  {
   "@type": "BreadcrumbList",
   "itemListElement": [
    {
     "@type": "ListItem",
     "position": 1,
     "name": "Главная",
     "item": "https://algorithmdubai.com/ru"
    },
    {
     "@type": "ListItem",
     "position": 2,
     "name": "Блог",
     "item": "https://algorithmdubai.com/blog-ru"
    },
    {
     "@type": "ListItem",
     "position": 3,
     "name": "Зимние лагеря в Дубае",
     "item": "https://algorithmdubai.com/zimnie-lagerya-v-dubae"
    }
   ]
  },
  {
   "@type": "FAQPage",
   "mainEntity": [
    {
     "@type": "Question",
     "name": "Когда зимние каникулы в школах Дубая в 2026 году?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "По календарю KHDA с 14 декабря 2026 по 3 января 2027 года. Последний учебный день 11 декабря, в школу дети возвращаются 4 января 2027 года."
     }
    },
    {
     "@type": "Question",
     "name": "С какого возраста берут в дневные лагеря?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Зависит от лагеря: многие принимают детей с 4-5 лет. В «Зимний экспресс» «Алгоритма» берут детей от 5,5 до 10 лет."
     }
    },
    {
     "@type": "Question",
     "name": "Можно ли купить не всю смену, а отдельные дни?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Во многих лагерях можно. В «Алгоритме» есть неделя, короткая неделя, отдельный день и день с поездкой."
     }
    },
    {
     "@type": "Question",
     "name": "Есть ли в Дубае лагеря на русском языке?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Есть, но их немного. «Зимний экспресс» в «Алгоритме» проходит на русском языке, а один час в день отдан занятиям русским в теме лагеря."
     }
    },
    {
     "@type": "Question",
     "name": "Что дать ребёнку с собой в лагерь?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Удобную одежду, бутылку для воды, перекус или ланчбокс, если питание не заказано, и запасную футболку. Подпишите все вещи."
     }
    },
    {
     "@type": "Question",
     "name": "Когда бронировать лагерь на зимние каникулы?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Чем раньше, тем лучше: группы в популярных лагерях ограничены, а первые две недели каникул заполняются быстрее всего."
     }
    }
   ]
  }
 ]
}
</script>
<script>
(function(){
  var LANG={label:'En',href:'https://algorithmdubai.com/winter-camps-dubai'};
  var NEWP='Блог ру лагерь', OLD=["Блог ру", "Home page", "Главная"];
  function rename(v){
    if(!v||v.indexOf(NEWP)===0) return null;
    for(var i=0;i<OLD.length;i++){ if(v.indexOf(OLD[i])===0){ var k=v.lastIndexOf(':'); var s=k>=0?v.slice(k+1).trim():''; return NEWP+': '+(s||'заявка'); } }
    return null;
  }
  function fix(){
    document.querySelectorAll('a').forEach(function(a){
      if(a.textContent.trim().toLowerCase()===LANG.label.toLowerCase()){a.setAttribute('href',LANG.href);}
    });
    document.querySelectorAll('input[name="formname"]').forEach(function(cur){
      var f=cur.form; if(!f) return;
      var key=cur.getAttribute('data-alg-orig')||cur.value; var m=rename(key); if(!m) return;
      f.querySelectorAll('input[name="formname"],input[name="tildaspec-formname"],input[name="programs"]').forEach(function(x){x.setAttribute('data-alg-orig',key);x.value=m;});
    });
  }
  if(document.readyState!=='loading'){fix();}else{document.addEventListener('DOMContentLoaded',fix);}
  window.addEventListener('load',fix);
})();
</script>
```

## Версия 2 (EN). Winter Camps in Dubai

| Поле | Значение |
|---|---|
| Страница-образец для копии | https://algorithmdubai.com/how-to-choose-a-school-in-dubai |
| Название страницы в Тильде | Blog EN: Winter Camps in Dubai |
| Адрес страницы | `winter-camps-dubai` |
| H1 | Winter Camps in Dubai 2026: How to Choose a Kids' Holiday Camp |
| Title (54 симв.) | `Winter Camps in Dubai 2026: How to Choose a Kids' Camp` |
| Description (139 симв.) | `Dubai winter break 2026-27 dates, types of kids' camps, 8 things to check and how to compare prices. Plus Winter Express camp at Algorithm.` |
| Соцсети: заголовок | Winter Camps in Dubai: How to Choose the Right One |
| Соцсети: описание | Break dates, types of camps, a checklist and questions to ask when booking. A guide from Algorithm Training Center. |
| Картинка для соцсетей | https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp |
| formname и programs, попап записи | `Blog eng camp: program selection` |
| formname и programs, попап пробного урока | `Blog eng camp: lesson` |
| formname и programs, красная форма | `Blog eng camp: consultation and dia` |
| Карточка на /blog: заголовок | Winter Camps in Dubai |
| Карточка на /blog: текст | 2026-27 break dates, types of camps and how to choose one for your child |
| Карточка на /blog: картинка | https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp |
| Карточка на /blog: ссылка | `https://algorithmdubai.com/winter-camps-dubai` |
| Вторая языковая версия | https://algorithmdubai.com/zimnie-lagerya-v-dubae |

### Блок H1

```html
<!-- Algorithm Dubai · blog article H1 (separate block above the article) -->
<style>
.alg-h1wrap{max-width:820px;margin:0 auto;padding:40px 20px 0;box-sizing:border-box}
.alg-h1{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:42px;font-weight:700;line-height:1.2;color:#1f1818;margin:0}
@media (max-width:640px){.alg-h1wrap{padding:28px 16px 4px}.alg-h1{font-size:28px}}
.t-rec:has(.alg-h1wrap)+.t-rec{padding-top:0 !important}
</style>
<div class="alg-h1wrap"><h1 class="alg-h1">Winter Camps in Dubai 2026: How to Choose a Kids' Holiday Camp</h1></div>
```

### HEAD (Настройки страницы → Дополнительно)

```html
<link rel="canonical" href="https://algorithmdubai.com/winter-camps-dubai">
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/winter-camps-dubai">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/zimnie-lagerya-v-dubae">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/winter-camps-dubai">
<meta property="og:locale" content="en_US">
```

### Код статьи (блок T123, вставить целиком)

```html
<!-- Algorithm Dubai · Winter Camps in Dubai (EN) · T123 HTML block on /winter-camps-dubai -->
<style>
.alg-art{--brand:#9e2744;--coral:#e1625c;--pink:#fee5e4;--ink:#1f1818;--grey:#494949;--line:#ecdfe2;
 font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;color:var(--ink);font-size:18px;line-height:1.65;
 max-width:820px;margin:0 auto;padding:8px 20px 72px;box-sizing:border-box}
.alg-art *{box-sizing:border-box}
.alg-art h2,.alg-art h3{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;color:var(--ink);line-height:1.25}
.alg-art h2{font-size:32px;font-weight:700;margin:64px 0 18px;padding-top:24px;border-top:2px solid var(--pink);scroll-margin-top:90px}
.alg-art h3{font-size:22px;font-weight:700;margin:36px 0 10px}
.alg-art p{margin:0 0 16px}
.alg-art a{color:var(--brand);text-decoration:underline;text-underline-offset:3px}
.alg-art a:hover{color:var(--coral)}
.alg-art ul,.alg-art ol{margin:0 0 18px;padding-left:24px}
.alg-art li{margin-bottom:6px}
.alg-art ul li::marker{color:var(--brand)}
.alg-art ol li::marker{color:var(--brand);font-weight:700}
.alg-byline{font-size:15px;color:var(--grey);margin:0 0 24px;line-height:2}
.alg-byline span{background:var(--pink);color:var(--brand);border-radius:999px;padding:3px 12px;font-weight:600;margin-right:10px}
.alg-lead{font-size:20px;color:var(--ink)}
.alg-toc{background:#fff7f6;border:1px solid var(--line);border-radius:20px;padding:24px 28px;margin:28px 0 8px}
.alg-toc b{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:14px;letter-spacing:.08em;text-transform:uppercase;color:var(--brand);margin-bottom:12px}
.alg-toc ol{columns:2;column-gap:32px;margin:0;padding-left:22px}
.alg-toc a{text-decoration:none;color:var(--ink)}
.alg-toc a:hover{color:var(--brand)}
.alg-note{background:var(--pink);border-left:5px solid var(--brand);border-radius:14px;padding:18px 22px;margin:22px 0}
.alg-note p:last-child{margin:0}
.alg-promo{background:var(--brand);color:#fff;border-radius:20px;padding:26px 28px;margin:30px 0}
.alg-promo p{margin:0 0 14px}
.alg-promo a{color:#fff}
.alg-promo .alg-btn{background:#fff;color:var(--brand)!important}
.alg-btn{display:inline-block;background:var(--brand);color:#fff!important;text-decoration:none!important;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600;font-size:16px;border-radius:12px;padding:13px 26px;transition:opacity .2s}
.alg-btn:hover{opacity:.88}
.alg-cards{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;margin:18px 0 22px}
.alg-card{border:1px solid var(--line);border-radius:16px;padding:18px 20px;background:#fff;font-size:16px;line-height:1.55}
.alg-card a{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:700;font-size:17px;text-decoration:none;margin-bottom:6px;color:var(--ink)}
.alg-card a:hover{color:var(--brand)}
.alg-card a::after{content:" ↗";color:var(--brand);font-weight:400}
.alg-art .alg-steps{list-style:none;padding:0;counter-reset:s}
.alg-steps li{counter-increment:s;position:relative;padding:4px 0 10px 52px;margin:0}
.alg-steps li::before{content:counter(s);position:absolute;left:0;top:0;width:36px;height:36px;border-radius:50%;background:var(--brand);color:#fff;font-weight:700;display:flex;align-items:center;justify-content:center;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif}
.alg-table{width:100%;border-collapse:separate;border-spacing:0;margin:18px 0 24px;font-size:16px;border:1px solid var(--line);border-radius:14px;overflow:hidden}
.alg-table th{background:var(--brand);color:#fff;text-align:left;padding:12px 14px;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600}
.alg-table td{padding:12px 14px;border-top:1px solid var(--line);vertical-align:top}
.alg-table tr:nth-child(even) td{background:#fff7f6}
.alg-faq details{border:1px solid var(--line);border-radius:14px;margin:0 0 10px;background:#fff}
.alg-faq summary{cursor:pointer;list-style:none;padding:16px 52px 16px 20px;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600;font-size:17px;position:relative}
.alg-faq summary::-webkit-details-marker{display:none}
.alg-faq summary::after{content:"+";position:absolute;right:20px;top:50%;transform:translateY(-50%);font-size:26px;color:var(--brand);font-weight:400}
.alg-faq details[open] summary::after{content:"–"}
.alg-faq details p{padding:0 20px 16px;margin:0}
.alg-sources{font-size:15px;color:var(--grey)}
.alg-final{text-align:center;background:#fff7f6;border-radius:20px;padding:34px 24px;margin-top:48px}
.alg-final p{font-size:19px;margin-bottom:18px}
.alg-fig{margin:26px 0 30px}
.alg-fig img{display:block;width:100%;height:auto;aspect-ratio:16/9;object-fit:cover;border-radius:20px}
.alg-fig figcaption{font-size:14px;color:var(--grey);margin-top:10px;text-align:center}
.alg-duo{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.alg-duo img{aspect-ratio:4/3}
.alg-duo figcaption{grid-column:1/-1;margin-top:0}
.alg-tl{display:flex;gap:0;margin:26px 0 30px;position:relative}
.alg-tl-item{flex:1;position:relative;padding:44px 10px 0;text-align:center;font-size:15px;line-height:1.45}
.alg-tl-item::before{content:"";position:absolute;top:15px;left:0;right:0;height:3px;background:var(--pink)}
.alg-tl-item:first-child::before{left:50%}.alg-tl-item:last-child::before{right:50%}
.alg-tl-item::after{content:"";position:absolute;top:6px;left:50%;transform:translateX(-50%);width:21px;height:21px;border-radius:50%;background:var(--brand);box-shadow:0 0 0 5px #fff}
.alg-tl-item b{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;color:var(--brand);font-size:16px;margin-bottom:4px}
.alg-ages{display:flex;align-items:flex-end;gap:12px;margin:24px 0 30px;height:300px}
.alg-age{flex:1;border-radius:16px 16px 6px 6px;background:var(--pink);padding:14px 12px;display:flex;flex-direction:column;justify-content:flex-start;font-size:14px;line-height:1.4}
.alg-age b{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:17px;color:var(--brand);margin-bottom:4px}
.alg-age:nth-child(1){height:52%}.alg-age:nth-child(2){height:68%}.alg-age:nth-child(3){height:84%}
.alg-age:nth-child(4){height:100%;background:var(--brand);color:#fff}.alg-age:nth-child(4) b{color:#fff}
.alg-khda{display:grid;grid-template-columns:repeat(6,1fr);gap:6px;margin:20px 0 8px}
.alg-khda div{border-radius:10px;padding:14px 6px;text-align:center;color:#fff;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:600;font-size:14px;line-height:1.25}
.alg-khda-cap{display:flex;justify-content:space-between;font-size:13px;color:var(--grey);margin-bottom:26px}
@media (max-width:640px){
 .alg-art{font-size:16px;padding:0 16px 56px}
 .alg-lead{font-size:18px}
 .alg-art h2{font-size:25px;margin-top:48px}
 .alg-art h3{font-size:19px}
 .alg-toc{padding:20px}
 .alg-toc ol{columns:1}
 .alg-cards{grid-template-columns:1fr}
 .alg-table{font-size:14px}
 .alg-table th,.alg-table td{padding:10px}
 .alg-tl{flex-direction:column;gap:0}
 .alg-tl-item{text-align:left;padding:0 0 18px 40px}
 .alg-tl-item::before{top:0;bottom:0;left:10px;right:auto;width:3px;height:auto}
 .alg-tl-item:first-child::before{left:10px;top:12px}.alg-tl-item:last-child::before{right:auto;bottom:auto;height:12px}
 .alg-tl-item::after{top:2px;left:0;transform:none}
 .alg-ages{height:auto;flex-direction:column;align-items:stretch}
 .alg-age{height:auto!important;border-radius:14px}
 .alg-khda{grid-template-columns:repeat(3,1fr)}
 .alg-fig img{border-radius:14px}
 .alg-duo{gap:8px}
}
.alg-card b{display:block;font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-weight:700;font-size:17px;color:var(--brand);margin-bottom:8px}
.alg-card ul{margin:0;padding-left:20px}
.alg-card li{margin-bottom:4px}
</style>

<article class="alg-art" lang="en" itemscope itemtype="https://schema.org/Article">
<meta itemprop="headline" content="Winter Camps in Dubai 2026: How to Choose a Kids' Holiday Camp">

<p class="alg-byline"><span>Parent's guide</span> By the Algorithm Training Center team · Updated <time datetime="2026-11-30">30 November 2026</time></p>

<p class="alg-lead">Winter break in Dubai schools lasts three weeks, and many parents are still working through it. Families handle it in different ways: a trip home, grandparents, a nanny or a day camp. Camps are the most popular option, but there are dozens of them in the city, and they differ more than their ads suggest.</p>

<p>Here are the 2026-27 winter break dates, the main types of camps, and what to look for so your child enjoys it and it works for your schedule.</p>

<figure class="alg-fig"><img src="https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp" alt="Children with lanyards on a sunny outing in a Dubai park" width="800" height="600"><figcaption>A good camp mixes activities, movement and outings</figcaption></figure>

<nav class="alg-toc" aria-label="Contents">
<b>Contents</b>
<ol>
<li><a href="#dates">Winter break dates</a></li>
<li><a href="#types">Types of camps</a></li>
<li><a href="#checklist">How to choose: 8 criteria</a></li>
<li><a href="#questions">What to ask when booking</a></li>
<li><a href="#budget">Comparing prices</a></li>
<li><a href="#prepare">Preparing your child</a></li>
<li><a href="#algorithm">Winter camp at Algorithm</a></li>
<li><a href="#faq">FAQ</a></li>
</ol>
</nav>

<h2 id="dates">When is winter break in Dubai in 2026?</h2>
<p>According to the KHDA academic calendar, winter break at all Dubai private schools starts on <b>Monday, 14 December 2026</b>. The last school day before it is Friday, 11 December. Pupils return on <b>Monday, 4 January 2027</b>. The dates are the same for September-start and April-start schools.</p>

<table class="alg-table">
<thead><tr><th>What</th><th>Date</th></tr></thead>
<tbody>
<tr><td>Last school day</td><td>Friday, 11 December 2026</td></tr>
<tr><td>Winter break</td><td>14 December 2026 to 3 January 2027</td></tr>
<tr><td>First day back</td><td>Monday, 4 January 2027</td></tr>
</tbody>
</table>

<div class="alg-note">
<p>Some international schools may shift the dates slightly in their own calendar. Check your school's calendar before booking a camp.</p>
</div>

<p>Camps usually open on the first day of the break. The busiest weeks, 14 to 25 December, fill up first, and the week between Christmas and New Year is often shorter because of the holidays.</p>

<h2 id="types">Types of kids' camps in Dubai</h2>
<p>Almost all camps in Dubai are day camps: you drop your child off in the morning and pick them up in the afternoon or early evening. By content, they fall into a few groups.</p>

<div class="alg-cards">
<div class="alg-card"><b>Sports</b><ul><li>Football, swimming, gymnastics, tennis, multi-sport.</li><li>Great for active kids.</li><li>Often held outdoors, which is worth considering even in winter.</li></ul></div>
<div class="alg-card"><b>Creative and STEM</b><ul><li>Robotics, science, coding, art, drama, cooking.</li><li>Children make things and take the results home.</li></ul></div>
<div class="alg-card"><b>Language</b><ul><li>Lessons and games in English, Russian or another language.</li><li>Useful if a language needs a boost or shouldn't fade over the break.</li></ul></div>
<div class="alg-card"><b>Mixed</b><ul><li>Workshops, language, movement and outings in one day.</li><li>A good fit for 5-10 year olds who find it hard to do one thing all day.</li></ul></div>
</div>

<h2 id="checklist">How to choose a camp: 8 criteria</h2>
<ol class="alg-steps">
<li><b>Age and groups.</b> Ask whether children are grouped by age. A six-year-old and a ten-year-old need different activities, and in a mixed group one of them will get bored.</li>
<li><b>Camp language.</b> If your child's English is still limited, a fully English-speaking camp can be stressful. If the goal is to improve a language, choose a camp where all activities run in it, not just one lesson a day.</li>
<li><b>Daily programme.</b> A good camp sends the schedule in advance. If the answer to "what will the children do on Tuesday?" is vague, that's a warning sign.</li>
<li><b>Balance.</b> Check that activities, movement and rest alternate. Six hours at a desk would tire any child during the holidays.</li>
<li><b>Hours and commute.</b> Compare the start and finish times with your working day. Ask about early drop-off or late pick-up. Factor in traffic: a camp 40 minutes away can take almost two hours a day.</li>
<li><b>Who runs it.</b> Ask who leads the sessions (teachers, camp leaders or students) and how many children there are per adult.</li>
<li><b>Outings.</b> Trips add variety, but check how children get there, who goes with them and whether the trip is included in the price.</li>
<li><b>Flexibility.</b> Can you book single days or only full weeks? Is there a trial day? What happens to your payment if your child gets sick?</li>
</ol>

<figure class="alg-fig"><img src="https://algorithmdubai-production.up.railway.app/blog-images/girl-drawing-at-desk.webp" alt="Girl drawing at a desk during a creative session" width="960" height="540" loading="lazy"><figcaption>In creative workshops, children take their own work home</figcaption></figure>

<h2 id="questions">What to ask when booking</h2>
<ul>
<li>How many children are in a group, and how many adults?</li>
<li>How do meals work: packed lunch or hot lunch, and how much does it cost?</li>
<li>What should my child bring every day?</li>
<li>How will I hear about my child's day?</li>
<li>Who can pick my child up, and how is that confirmed?</li>
<li>What are the cancellation and transfer terms?</li>
<li>Does the price include VAT?</li>
</ul>

<h2 id="budget">How to compare prices</h2>
<p>Camp prices are hard to compare directly: some quote a daily rate, others a weekly or full-session price. To compare fairly:</p>
<ul>
<li><b>Convert everything to a daily price</b> and factor in the hours: an 8:00-13:00 day and a 10:00-16:00 day aren't the same thing.</li>
<li><b>Check whether 5% VAT is included.</b> Some camps include it upfront, others add it at checkout.</li>
<li><b>Add the extras:</b> meals, trips, materials, transport.</li>
<li><b>Ask about discounts</b> for early booking, several weeks or siblings.</li>
</ul>

<h2 id="prepare">How to prepare your child for camp</h2>
<ol>
<li><b>Talk about it in advance:</b> show photos and the programme, and mention the teachers' names if you know them.</li>
<li><b>Start small</b> if it's their first camp: a trial day or one week rather than the whole break.</li>
<li><b>Pack comfortable clothes</b> and label everything, including the water bottle and lunchbox.</li>
<li><b>Plan the commute</b> so mornings don't turn into a rush.</li>
<li><b>In the evening, ask what they actually did</b> rather than "how was it?". It's an easier way to tell whether they like it.</li>
</ol>

<div class="alg-promo">
<p>Looking for a Russian-language winter camp for a child aged 5.5-10? Winter Express at Algorithm runs from 14 to 31 December, and you can book a week or single days.</p>
<a class="alg-btn" href="#reg">Ask about the camp</a>
</div>

<h2 id="algorithm">Winter Express camp at Algorithm</h2>
<p>The camp is for children <b>aged 5.5 to 10</b> and takes place at Algorithm Training Center in Knowledge Village (block 2B, office G20). It runs alongside the school break, <b>from 14 to 31 December 2026</b>, 10:00 to 16:00. The camp is run in Russian, which makes it a good fit for Russian-speaking families who want their child to keep the language over the holidays.</p>

<figure class="alg-fig"><img src="https://algorithmdubai-production.up.railway.app/blog-images/cooking-class-boy-decorating-donuts.webp" alt="Boy decorating doughnuts with chocolate and sprinkles at a workshop" width="800" height="600" loading="lazy"><figcaption>Workshops take up two hours of every camp day</figcaption></figure>

<h3>A typical day</h3>
<ul>
<li>2 hours of themed workshops: art, science and engineering;</li>
<li>1 hour of Russian linked to the camp theme: reading, speaking, word games and creative writing;</li>
<li>brain games, quizzes and quests;</li>
<li>active games, relays and team challenges;</li>
<li>breaks for meals and rest.</li>
</ul>

<h3>Three weeks, three themes</h3>
<table class="alg-table">
<thead><tr><th>Week</th><th>Theme</th><th>What's included</th></tr></thead>
<tbody>
<tr><td><b>1</b></td><td>Winter journey: from snowflakes to fairy tales</td><td>Art workshops, a "Snow City" architecture studio, drama, winter quizzes and a trip to a New Year tree celebration</td></tr>
<tr><td><b>2</b></td><td>A world of discoveries and inventions</td><td>Science lab, engineering studio, a polar research station project, inventors' workshop and logic missions</td></tr>
<tr><td><b>3</b></td><td>The great winter expedition</td><td>Animation studio, music workshop, winter games, an adventure quest and a final celebration with project presentations</td></tr>
</tbody>
</table>

<h3>Prices (including VAT)</h3>
<table class="alg-table">
<thead><tr><th>Option</th><th>Price</th></tr></thead>
<tbody>
<tr><td>One week (14-25 December)</td><td>AED 1,449</td></tr>
<tr><td>Short week (28-31 December)</td><td>AED 1,155</td></tr>
<tr><td>Single day</td><td>AED 325.50</td></tr>
<tr><td>Day with a trip</td><td>AED 420</td></tr>
</tbody>
</table>
<p>A hot meal option is available, with 5% off when you book two weeks or more and a sibling discount. For current terms and booking, send us a request and we'll get back to you, or see the <a href="https://algorithmdubai.com/holidays">camp page</a> (in Russian).</p>

<h2 id="faq">FAQ</h2>
<div class="alg-faq">
<details><summary>When is winter break in Dubai schools in 2026?</summary><p>According to the KHDA calendar, from 14 December 2026 to 3 January 2027. The last school day is 11 December, and pupils return on 4 January 2027.</p></details>
<details><summary>What age do day camps in Dubai accept?</summary><p>It depends on the camp: many take children from 4 or 5. Winter Express at Algorithm is for children aged 5.5 to 10.</p></details>
<details><summary>Can I book single days instead of a full week?</summary><p>Many camps allow it. At Algorithm you can book a week, a short week, a single day or a day with a trip.</p></details>
<details><summary>Are there Russian-language camps in Dubai?</summary><p>Yes, but not many. Winter Express at Algorithm runs in Russian, with one hour a day of Russian linked to the camp theme.</p></details>
<details><summary>What should my child bring to camp?</summary><p>Comfortable clothes, a water bottle, a snack or packed lunch if meals aren't booked, and a spare T-shirt. Label everything.</p></details>
<details><summary>When should I book a winter camp?</summary><p>The earlier the better: places at popular camps are limited, and the first two weeks of the break fill up fastest.</p></details>
</div>

<h2 id="sources">Sources</h2>
<div class="alg-sources">
<ul>
<li><a href="https://web.khda.gov.ae/en/resources/academic-calendar-dubai-private-schools?utm_source=algorithmdubai&utm_medium=referral&utm_campaign=blog_camp_en" target="_blank" rel="noopener">KHDA</a>: academic calendar for Dubai private schools;</li>
<li><a href="https://gulfnews.com/living-in-uae/education/uae-school-winter-break-2026-2027-calendar-1.500733406?utm_source=algorithmdubai&utm_medium=referral&utm_campaign=blog_camp_en" target="_blank" rel="noopener">Gulf News</a>: 2026-27 winter break dates.</li>
</ul>
</div>

<div class="alg-final">
<p>Algorithm Training Center in Dubai: holiday camps, school preparation, the Russian curriculum and courses for children.</p>
<a class="alg-btn" href="#reg">Book a consultation</a>
</div>
</article>

<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Article",
   "headline": "Winter Camps in Dubai 2026: How to Choose a Kids' Holiday Camp",
   "description": "Dubai winter break 2026-27 dates, types of kids' camps, 8 things to check, questions to ask when booking and how to compare prices. Plus Winter Express camp at Algorithm.",
   "inLanguage": "en",
   "datePublished": "2026-11-30",
   "dateModified": "2026-11-30",
   "mainEntityOfPage": "https://algorithmdubai.com/winter-camps-dubai",
   "image": "https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp",
   "author": {
    "@type": "Organization",
    "name": "Algorithm Training Center",
    "url": "https://algorithmdubai.com/"
   },
   "publisher": {
    "@type": "Organization",
    "name": "Algorithm Training Center",
    "url": "https://algorithmdubai.com/"
   }
  },
  {
   "@type": "BreadcrumbList",
   "itemListElement": [
    {
     "@type": "ListItem",
     "position": 1,
     "name": "Home",
     "item": "https://algorithmdubai.com/"
    },
    {
     "@type": "ListItem",
     "position": 2,
     "name": "Blog",
     "item": "https://algorithmdubai.com/blog"
    },
    {
     "@type": "ListItem",
     "position": 3,
     "name": "Winter Camps in Dubai",
     "item": "https://algorithmdubai.com/winter-camps-dubai"
    }
   ]
  },
  {
   "@type": "FAQPage",
   "mainEntity": [
    {
     "@type": "Question",
     "name": "When is winter break in Dubai schools in 2026?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "According to the KHDA calendar, from 14 December 2026 to 3 January 2027. The last school day is 11 December, and pupils return on 4 January 2027."
     }
    },
    {
     "@type": "Question",
     "name": "What age do day camps in Dubai accept?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "It depends on the camp: many take children from 4 or 5. Winter Express at Algorithm is for children aged 5.5 to 10."
     }
    },
    {
     "@type": "Question",
     "name": "Can I book single days instead of a full week?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Many camps allow it. At Algorithm you can book a week, a short week, a single day or a day with a trip."
     }
    },
    {
     "@type": "Question",
     "name": "Are there Russian-language camps in Dubai?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Yes, but not many. Winter Express at Algorithm runs in Russian, with one hour a day of Russian linked to the camp theme."
     }
    },
    {
     "@type": "Question",
     "name": "What should my child bring to camp?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "Comfortable clothes, a water bottle, a snack or packed lunch if meals aren't booked, and a spare T-shirt. Label everything."
     }
    },
    {
     "@type": "Question",
     "name": "When should I book a winter camp?",
     "acceptedAnswer": {
      "@type": "Answer",
      "text": "The earlier the better: places at popular camps are limited, and the first two weeks of the break fill up fastest."
     }
    }
   ]
  }
 ]
}
</script>
<script>
(function(){
  var LANG={label:'RU',href:'https://algorithmdubai.com/zimnie-lagerya-v-dubae'};
  var NEWP='Blog eng camp', OLD=["Blog eng", "Living in Dubai with kids", "Home page"];
  function rename(v){
    if(!v||v.indexOf(NEWP)===0) return null;
    for(var i=0;i<OLD.length;i++){ if(v.indexOf(OLD[i])===0){ var k=v.lastIndexOf(':'); var s=k>=0?v.slice(k+1).trim():''; return NEWP+': '+(s||'request'); } }
    return null;
  }
  function fix(){
    document.querySelectorAll('a').forEach(function(a){
      if(a.textContent.trim().toLowerCase()===LANG.label.toLowerCase()){a.setAttribute('href',LANG.href);}
    });
    document.querySelectorAll('input[name="formname"]').forEach(function(cur){
      var f=cur.form; if(!f) return;
      var key=cur.getAttribute('data-alg-orig')||cur.value; var m=rename(key); if(!m) return;
      f.querySelectorAll('input[name="formname"],input[name="tildaspec-formname"],input[name="programs"]').forEach(function(x){x.setAttribute('data-alg-orig',key);x.value=m;});
    });
  }
  if(document.readyState!=='loading'){fix();}else{document.addEventListener('DOMContentLoaded',fix);}
  window.addEventListener('load',fix);
})();
</script>
```

---

## Отчёт, который нужно вернуть

Для каждой версии: опубликованный адрес, что сделано по шагам 1-10, что не получилось и почему (со скриншотом), значения formname во всех трёх формах, работает ли переключатель языка. Отдельно: ссылки на хабы /blog-ru и /blog со скриншотом новых карточек.
