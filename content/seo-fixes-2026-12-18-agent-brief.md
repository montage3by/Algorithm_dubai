# Задача для браузерного агента: две правки algorithmdubai.com (18 декабря)

Сайт на Тильде, проект **algorithmdubai.com**. Две задачи: исправить кнопку «En» в русской статье про каникулы и добавить новые статьи в разделы блога. Тексты и код готовы, ничего не придумывай сам. После правок каждой страницы нажимай «Опубликовать».

## Чего не делать

- Не трогать «HTML-код для вставки внутрь head» в **настройках сайта**: там код конверсий Google Ads. Правка в задаче 1 делается в **настройках страницы**.
- Не менять и не двигать существующий Zero Block с карточками на /blog-ru и /blog.
- Не менять страницы, которых нет в этом брифе, и общий хедер сайта.
- Не снимать страницы с публикации и не отправлять тестовые заявки.

## 1. Кнопка «En» на /zimnie-kanikuly-v-dubae-s-detmi

Сейчас кнопка «En» в меню статьи ведёт на `/moscow-dubai-one-school`, а должна вести на английскую статью про каникулы. Причина: в коде head остался скрипт, скопированный из статьи «Москва – Дубай».

1. Открой «Настройки страницы» → «Ещё» → «HTML-код для вставки внутрь head».
2. Найди и удали **только** этот скрипт, целиком, от `<script>` до `</script>`:

```html
<script>document.addEventListener('DOMContentLoaded',function(){document.querySelectorAll('a').forEach(function(a){if(a.textContent.trim().toLowerCase()==='en')a.setAttribute('href','https://algorithmdubai.com/moscow-dubai-one-school');});});</script>
```

В коде может не быть переносов строк, а кавычки могут быть двойными. Ищи по фрагменту `moscow-dubai-one-school`: на этой странице он должен встречаться только в этом скрипте.

3. **Не трогай** второй скрипт, который начинается с `(function(){` и содержит `var LANG={'label': 'En', 'href': 'https://algorithmdubai.com/winter-break-dubai-with-kids'}`. Он ставит правильную ссылку и переименовывает заявки с формы. Строки `hreflang` тоже не трогай.
4. Сохрани и опубликуй.

**Проверка:** открой /zimnie-kanikuly-v-dubae-s-detmi в новой вкладке, дождись загрузки и нажми «En» в меню. Должна открыться `https://algorithmdubai.com/winter-break-dubai-with-kids`. Проверь также на мобильной ширине: меню-бургер, затем «En».

## 2. Полоса «Новое в блоге» на /blog-ru и /blog

Карточки статей на этих страницах собраны в одном Zero Block, и добавить туда карточку без перекомпоновки нельзя. Поэтому новые статьи ставим отдельным блоком **над** Zero Block с карточками.

**Как вставить:**
1. Открой страницу в редакторе. Найди Zero Block с карточками статей (первая карточка в нём «Москва — Дубай» / «Moscow to Dubai»).
2. Нажми «+» **над** этим блоком и добавь блок **T123** (Другое → HTML-код).
3. Открой «Контент» нового блока, вставь код целиком, от `<!--` до последнего `</div>`. Сохрани.
4. Опубликуй страницу и проверь: полоса стоит над карточками, все ссылки открываются, на мобильном карточки идут в столбик.

### Код для /blog-ru

```html
<!-- Algorithm · Новое в блоге (RU) -->
<style>
.alg-new{font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;max-width:1160px;margin:0 auto;padding:40px 20px 24px;box-sizing:border-box}
.alg-new *{box-sizing:border-box}
.alg-new h2{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:28px;font-weight:700;color:#1f1818;margin:0 0 24px}
.alg-new-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.alg-new a.card{display:block;background:#fff7f6;border:1px solid #ecdfe2;border-left:5px solid #9e2744;border-radius:16px;padding:22px 24px;text-decoration:none;color:#1f1818;transition:box-shadow .2s}
.alg-new a.card:hover{box-shadow:0 6px 20px rgba(158,39,68,.12)}
.alg-new .tag{font-size:13px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:#9e2744;margin:0 0 8px}
.alg-new .ttl{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:19px;font-weight:700;line-height:1.3;margin:0 0 8px}
.alg-new .txt{font-size:16px;line-height:1.5;color:#494949;margin:0 0 12px}
.alg-new .more{font-size:15px;font-weight:600;color:#9e2744}
</style>
<div class="alg-new">
<h2>Новое в блоге</h2>
<div class="alg-new-grid">
<a class="card" href="https://algorithmdubai.com/zimnie-kanikuly-v-dubae-s-detmi">
<p class="tag">Каникулы</p>
<p class="ttl">Зимние каникулы в Дубае с детьми: три недели, которые запомнятся</p>
<p class="txt">Куда пойти с ребёнком, как сохранить режим и русский язык и лагерь «Зимний экспресс».</p>
<p class="more">Читать статью →</p>
</a>
<a class="card" href="https://algorithmdubai.com/why_rus">
<p class="tag">Русский язык</p>
<p class="ttl">Зачем ребёнку русский язык за границей</p>
<p class="txt">Мнения экспертов и опыт семей в Дубае.</p>
<p class="more">Читать статью →</p>
</a>
<a class="card" href="https://algorithmdubai.com/rus_in_dubai">
<p class="tag">Русский язык</p>
<p class="ttl">Русский язык для детей в Дубае</p>
<p class="txt">Онлайн-школа, репетитор или очный центр: чем отличаются форматы и как выбрать.</p>
<p class="more">Читать статью →</p>
</a>
</div>
</div>
```

### Код для /blog

```html
<!-- Algorithm · New on the blog (EN) -->
<style>
.alg-new{font-family:var(--t-text-font,'Open Sans'),Arial,sans-serif;max-width:1160px;margin:0 auto;padding:40px 20px 24px;box-sizing:border-box}
.alg-new *{box-sizing:border-box}
.alg-new h2{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:28px;font-weight:700;color:#1f1818;margin:0 0 24px}
.alg-new-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.alg-new a.card{display:block;background:#fff7f6;border:1px solid #ecdfe2;border-left:5px solid #9e2744;border-radius:16px;padding:22px 24px;text-decoration:none;color:#1f1818;transition:box-shadow .2s;max-width:560px}
.alg-new a.card:hover{box-shadow:0 6px 20px rgba(158,39,68,.12)}
.alg-new .tag{font-size:13px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:#9e2744;margin:0 0 8px}
.alg-new .ttl{font-family:var(--t-headline-font,'Montserrat'),Arial,sans-serif;font-size:19px;font-weight:700;line-height:1.3;margin:0 0 8px}
.alg-new .txt{font-size:16px;line-height:1.5;color:#494949;margin:0 0 12px}
.alg-new .more{font-size:15px;font-weight:600;color:#9e2744}
</style>
<div class="alg-new">
<h2>New on the blog</h2>
<div class="alg-new-grid">
<a class="card" href="https://algorithmdubai.com/winter-break-dubai-with-kids">
<p class="tag">Winter break</p>
<p class="ttl">Things to Do with Kids in Dubai This Winter Break</p>
<p class="txt">Where to go, how to keep a routine and Russian alive, and the Winter Express camp.</p>
<p class="more">Read the article →</p>
</a>
</div>
</div>
```

## Отчёт

По каждой задаче: сделано или не сделано и почему. Для задачи 1 напиши, куда ведёт «En» после публикации на десктопе и на мобильном. Для задачи 2 напиши, над каким блоком встала полоса.
