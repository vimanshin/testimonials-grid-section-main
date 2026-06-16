# Frontend Mentor - Решение секции «Testimonials grid section»

Это решение задачи [Testimonials grid section на Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Задачи Frontend Mentor помогают улучшить навыки программирования через создание реалистичных проектов.

## Содержание

- [Обзор](#обзор)
  - [Задача](#задача)
  - [Скриншот](#скриншот)
  - [Ссылки](#ссылки)
- [Мой процесс](#мой-процесс)
  - [Использованные технологии](#использованные-технологии)
  - [Чему я научился](#чему-я-научился)

## Обзор

### Задача

Пользователи должны иметь возможность:

- Видеть оптимальную раскладку сайта в зависимости от размера экрана их устройства

### Скриншот

![](./design/desktop-design.jpg)

### Ссылки

- URL живого сайта: [Ссылка на живой сайт](https://vimanshin.github.io/testimonials-grid-section-main/)

## Мой процесс

### Использованные технологии

- Семантическая разметка HTML5 (`article`, `blockquote`, `main`, `section`)
- SCSS (Sass) — переменные, миксины, партиалы, `@use`
- CSS Flexbox — раскладка внутри карточки
- CSS Grid — адаптивная сетка страницы (`grid-template-areas`)
- Mobile-first подход — три брейкпоинта: 375px / 768px / 1114px

### Чему я научился

Научился строить адаптивную сетку через `grid-template-areas` — 
это позволяет описывать раскладку наглядно, как ASCII-схему, 
и легко перекраивать её под разные экраны.
Разобрался с архитектурой SCSS: разбивка на партиалы (`_variables`, 
`_mixins`, `_global`, `_card`), подключение через `@use` вместо 
устаревшего `@import`, обращение к переменным через namespace.
Узнал разницу между `border` и `outline`: `border` уменьшает 
содержимое при `box-sizing: border-box`, а `outline` рисуется 
снаружи и не влияет на размеры — это важно для аватаров.
Научился работать с Figma Inspect: снимать точные значения цветов, 
типографики и отступов с конкретных узлов макета.
```css
/* Адаптивная сетка через grid-template-areas */
.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-areas:
    'daniel   daniel   jonathan kira'
    'jeanette patrick  patrick  kira';
}