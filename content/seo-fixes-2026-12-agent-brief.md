# Задача для браузерного агента: SEO-правки на algorithmdubai.com

Сайт на Тильде, проект **algorithmdubai.com** (образовательный центр «Алгоритм» в Дубае). Нужно внести правки по итогам SEO-проверки от 2 декабря 2026. Все тексты и код готовы ниже, ничего не придумывай сам.

**Порядок:** блок A, потом B, C, D. После каждой страницы нажимай «Опубликовать».

## Чего не делать

- Не трогать «HTML-код для вставки внутрь head» в **настройках сайта** (там код конверсий Google Ads). Работаем только с настройками **отдельных страниц**.
- Не удалять и не снимать с публикации страницы. Только то, что написано ниже.
- Не менять существующий код в HEAD страниц: новый код **добавляется в конец** поля.
- Не отправлять тестовые заявки.

## A. Карточки статей на хабах блога

На хабе продублируй карточку существующей статьи и замени картинку, заголовок, текст и ссылку. Новые карточки ставь **первыми**, в порядке таблицы. Если карточка уже есть, не дублируй.

| Хаб | Заголовок | Текст | Картинка | Ссылка |
|---|---|---|---|---|
| /blog-ru | Зимние лагеря в Дубае | Даты каникул 2026-27, виды лагерей и как выбрать лагерь для ребёнка | https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp | `https://algorithmdubai.com/zimnie-lagerya-v-dubae` |
| /blog-ru | Подготовка к школе в Дубае | Чек-лист готовности к школе для детей 5-6 лет и привычки для дома | https://algorithmdubai-production.up.railway.app/blog-images/kids-shapes-activity-with-parents.webp | `https://algorithmdubai.com/podgotovka-k-shkole-v-dubae` |
| /blog | Winter Camps in Dubai | 2026-27 break dates, types of camps and how to choose one for your child | https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp | `https://algorithmdubai.com/winter-camps-dubai` |
| /blog | Preparing for School in Dubai | A school readiness checklist for ages 5-6 and simple habits for home | https://algorithmdubai-production.up.railway.app/blog-images/kids-shapes-activity-with-parents.webp | `https://algorithmdubai.com/preparing-for-school-in-dubai` |

## B. Код в HEAD страниц

Для каждой страницы: **Настройки страницы → Дополнительно → HTML-код для вставки внутрь HEAD**. Добавь код **в конец** поля (то, что там уже есть, оставь). Сохрани и опубликуй страницу.

Если в поле уже есть строки `hreflang` с такими же адресами, не дублируй их.

### / (Главная EN): hreflang, язык страницы и карточка организации

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/ru">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/">
<script>document.documentElement.setAttribute('lang','en');</script>
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": [
    "EducationalOrganization",
    "LocalBusiness"
   ],
   "@id": "https://algorithmdubai.com/#org",
   "name": "Algorithm Training Center",
   "alternateName": "Образовательный центр «Алгоритм»",
   "url": "https://algorithmdubai.com/",
   "telephone": "+971526542959",
   "address": {
    "@type": "PostalAddress",
    "streetAddress": "Knowledge Village, Block 2B, Office G20",
    "addressLocality": "Dubai",
    "addressCountry": "AE"
   },
   "openingHoursSpecification": [
    {
     "@type": "OpeningHoursSpecification",
     "dayOfWeek": [
      "Monday",
      "Tuesday",
      "Wednesday",
      "Thursday",
      "Friday",
      "Saturday"
     ],
     "opens": "09:00",
     "closes": "18:00"
    }
   ],
   "sameAs": [
    "https://www.instagram.com/algorithm_dubai/",
    "https://t.me/algorithm_dubai"
   ]
  },
  {
   "@type": "WebSite",
   "@id": "https://algorithmdubai.com/#website",
   "url": "https://algorithmdubai.com/",
   "name": "Algorithm Training Center Dubai",
   "inLanguage": "en",
   "publisher": {
    "@id": "https://algorithmdubai.com/#org"
   }
  }
 ]
}
</script>
```

### /ru (Главная RU): hreflang и карточка организации

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/ru">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/">
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": [
    "EducationalOrganization",
    "LocalBusiness"
   ],
   "@id": "https://algorithmdubai.com/#org",
   "name": "Образовательный центр «Алгоритм»",
   "alternateName": "Algorithm Training Center",
   "url": "https://algorithmdubai.com/ru",
   "telephone": "+971526542959",
   "address": {
    "@type": "PostalAddress",
    "streetAddress": "Knowledge Village, Block 2B, Office G20",
    "addressLocality": "Dubai",
    "addressCountry": "AE"
   },
   "openingHoursSpecification": [
    {
     "@type": "OpeningHoursSpecification",
     "dayOfWeek": [
      "Monday",
      "Tuesday",
      "Wednesday",
      "Thursday",
      "Friday",
      "Saturday"
     ],
     "opens": "09:00",
     "closes": "18:00"
    }
   ],
   "sameAs": [
    "https://www.instagram.com/algorithm_dubai/",
    "https://t.me/algorithm_dubai"
   ]
  }
 ]
}
</script>
```

### /5days (5-дневная программа): разметка услуги и хлебные крошки

```html
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Service",
   "name": "Российская школа в Дубае: очная программа для 1-4 классов",
   "description": "Обучение по ФГОС пять дней в неделю с усиленным английским. Прикрепление к московской школе «Алгоритм», все аттестации проходят в Дубае.",
   "url": "https://algorithmdubai.com/5days",
   "provider": {
    "@type": "EducationalOrganization",
    "@id": "https://algorithmdubai.com/#org",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   },
   "areaServed": {
    "@type": "City",
    "name": "Dubai"
   },
   "inLanguage": "ru"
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
     "name": "5-дневная программа",
     "item": "https://algorithmdubai.com/5days"
    }
   ]
  }
 ]
}
</script>
```

### /weekends (Российская программа выходного дня): разметка услуги и хлебные крошки

```html
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Service",
   "name": "Российская программа для учеников международных школ Дубая",
   "description": "Российская программа по ФГОС для 1-8 классов: очно по пятницам или субботам плюс онлайн-уроки. Промежуточные аттестации без поездок в Москву.",
   "url": "https://algorithmdubai.com/weekends",
   "provider": {
    "@type": "EducationalOrganization",
    "@id": "https://algorithmdubai.com/#org",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   },
   "areaServed": {
    "@type": "City",
    "name": "Dubai"
   },
   "inLanguage": "ru"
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
     "name": "Российская программа выходного дня",
     "item": "https://algorithmdubai.com/weekends"
    }
   ]
  }
 ]
}
</script>
```

### /preparatory (Нулёвка): разметка услуги и хлебные крошки

```html
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Service",
   "name": "Подготовка к школе в Дубае для детей от 5,5 лет",
   "description": "Подготовка к российской и международной школе для детей от 5,5 лет: грамота, математика, развитие речи и английский. По субботам или 5 дней в неделю.",
   "url": "https://algorithmdubai.com/preparatory",
   "provider": {
    "@type": "EducationalOrganization",
    "@id": "https://algorithmdubai.com/#org",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   },
   "areaServed": {
    "@type": "City",
    "name": "Dubai"
   },
   "inLanguage": "ru"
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
     "name": "Подготовка к школе",
     "item": "https://algorithmdubai.com/preparatory"
    }
   ]
  }
 ]
}
</script>
```

### /courses (Курсы): разметка услуги и хлебные крошки

```html
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Service",
   "name": "Курсы для детей в Дубае",
   "description": "Языковые, академические и творческие курсы для детей от 5,5 лет: русский и английский, арабский, русская математика, шахматы, живопись, столярка.",
   "url": "https://algorithmdubai.com/courses",
   "provider": {
    "@type": "EducationalOrganization",
    "@id": "https://algorithmdubai.com/#org",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   },
   "areaServed": {
    "@type": "City",
    "name": "Dubai"
   },
   "inLanguage": "ru"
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
     "name": "Курсы",
     "item": "https://algorithmdubai.com/courses"
    }
   ]
  }
 ]
}
</script>
```

### /holidays (Лагерь): разметка события (смена 14-31 декабря) и хлебные крошки

```html
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Event",
   "name": "Зимний лагерь «Зимний экспресс» для детей 5,5-10 лет",
   "description": "Лагерь на русском языке в Дубае: тематические мастер-классы, наука, творчество, квесты и час русского языка каждый день, с 10:00 до 16:00.",
   "startDate": "2026-12-14T10:00:00+04:00",
   "endDate": "2026-12-31T16:00:00+04:00",
   "eventStatus": "https://schema.org/EventScheduled",
   "eventAttendanceMode": "https://schema.org/OfflineEventAttendanceMode",
   "location": {
    "@type": "Place",
    "name": "Центр «Алгоритм», Knowledge Village",
    "address": {
     "@type": "PostalAddress",
     "streetAddress": "Knowledge Village, Block 2B, Office G20",
     "addressLocality": "Dubai",
     "addressCountry": "AE"
    }
   },
   "image": [
    "https://algorithmdubai-production.up.railway.app/blog-images/kids-group-outing-dubai.webp"
   ],
   "organizer": {
    "@type": "EducationalOrganization",
    "@id": "https://algorithmdubai.com/#org",
    "name": "Образовательный центр «Алгоритм»",
    "url": "https://algorithmdubai.com/ru"
   },
   "offers": {
    "@type": "Offer",
    "name": "Неделя (14-25 декабря)",
    "price": "1449",
    "priceCurrency": "AED",
    "availability": "https://schema.org/InStock",
    "url": "https://algorithmdubai.com/holidays",
    "validFrom": "2026-11-01T00:00:00+04:00"
   },
   "typicalAgeRange": "5-10",
   "inLanguage": "ru"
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
     "name": "Лагерь",
     "item": "https://algorithmdubai.com/holidays"
    }
   ]
  }
 ]
}
</script>
```

### /blog (Блог EN): hreflang и язык страницы

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/blog">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/blog-ru">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/blog">
<script>document.documentElement.setAttribute('lang','en');</script>
```

### /blog-ru (Блог RU): hreflang

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/blog">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/blog-ru">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/blog">
```

### /living-in-dubai-with-kids (Living in Dubai with kids): hreflang и язык страницы

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/living-in-dubai-with-kids">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/dubai_family_info_ru">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/living-in-dubai-with-kids">
<script>document.documentElement.setAttribute('lang','en');</script>
```

### /dubai_family_info_ru (Жизнь в Дубае с детьми): hreflang

```html
<link rel="alternate" hreflang="en" href="https://algorithmdubai.com/living-in-dubai-with-kids">
<link rel="alternate" hreflang="ru" href="https://algorithmdubai.com/dubai_family_info_ru">
<link rel="alternate" hreflang="x-default" href="https://algorithmdubai.com/living-in-dubai-with-kids">
```

### /how-to-choose-a-school-in-dubai, /preparing-for-school-in-dubai, /winter-camps-dubai (3 английские статьи): добавить одну строку в конец HEAD каждой статьи (остальное там уже есть)

```html
<script>document.documentElement.setAttribute('lang','en');</script>
```

## C. Заголовки и метаданные

H1 меняй прямо в тексте блока на странице (стиль, размер и цвет не трогай). Title и Description: **Настройки страницы → Главное**.

| Страница | Что | Сейчас | Новое значение |
|---|---|---|---|
| /holidays | H1 | Лагерь «ЗИМНИЙ ЭКСПРЕСС» | `Зимний лагерь в Дубае «Зимний экспресс»` |
| /blog-ru | H1 | алгоритм блог | `Блог для родителей в Дубае` |
| /blog | H1 | Algorithm blog | `Blog for Parents in Dubai` |
| /olympiad_ru_registration | H1 | Олимпиада по русскому языку в дубае | `Олимпиада по русскому языку в Дубае` |
| /online_dubai | Title | Школа Алгоритм - Дубай | `Онлайн-школа «Алгоритм»: российская программа в Дубае` |
| /a-club_dubai | Title | А - Клуб, Дубай. Профессии изнутри | `А-Клуб в Дубае: профориентация для подростков 11-16 лет` |
| /a-club_dubai | Description | Профориентационный клуб для подростков 11–16 лет | Dubai, Knowledge Village | `Профориентационный клуб для подростков 11-16 лет в Дубае: знакомство с профессиями изнутри. Центр «Алгоритм», Knowledge Village.` |
| /quests | Description | Центр "Алгоритм" приглашает детей 5,5 лет в яркое путешествие… | `Литературные квесты для детей от 5,5 лет в Дубае: путешествие по мотивам детских книг. Центр «Алгоритм», Knowledge Village.` |
| /intensives | Description | Наши онлайн-интенсивы помогают детям развивать языки… (175 симв.) | `Онлайн-интенсивы центра «Алгоритм» для детей: языки, творческие способности и гибкие навыки через практику и интересные задания.` |

## D. Закрыть от индексации

Для каждой страницы включи запрет индексации в настройках страницы (у Тильды опция есть в настройках страницы: «Запретить поисковикам индексировать эту страницу» или похожая). Если такой опции не нашёл, добавь в конец HEAD страницы строку `<meta name="robots" content="noindex">`. Страницы **не снимай с публикации**: часть из них могут использоваться в рекламе или рассылках.

| Страница | Почему |
|---|---|
| /book | список книг клуба, 6 слов текста |
| /a-club_books | страница книжного клуба, 3 слова текста |
| /russian_courses | дубль /courses, canonical уже ведёт на /courses |
| /russian_online | дубль /russkiy-online, canonical уже ведёт туда, нет H1 |
| /black_friday | акция закончилась |

## Проверка и отчёт

1. Открой /blog-ru и /blog: новые карточки стоят первыми и ведут на статьи.
2. Для каждой страницы из блока B открой «Просмотр кода страницы» и найди `hreflang` или `application/ld+json`.
3. Отчёт: по каждому блоку A-D что сделано, что не получилось и почему (со скриншотом). Отдельно перечисли страницы, где в HEAD уже был похожий код.
