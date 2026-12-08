# parrotschool-website — перенаправлення

Сайт Parrot School переїхав на https://parrotschool.com.ua (Next.js, репозиторій parrotschool-web).
У цьому репозиторії лишилися тільки сторінки-перенаправлення для старих адрес GitHub Pages
(meta refresh 0 + location.replace + canonical на нову адресу + noindex):

| Стара сторінка | Нова адреса |
|---|---|
| `/` , `/index.html` | https://parrotschool.com.ua/ |
| `/pages/vykladachi.html` | https://parrotschool.com.ua/pages/vykladachi |
| `/pages/tabir.html` | https://parrotschool.com.ua/pages/tabir |
| `/pages/reviews.html` | https://parrotschool.com.ua/pages/reviews |
| `/pages/events-calendar.html` | https://parrotschool.com.ua/pages/events-calendar |
| будь-яка інша (`404.html`) | той самий шлях на https://parrotschool.com.ua |

Файл `CNAME` лишається: поки домен прив'язаний до Pages, GitHub сам віддає 301 з github.io на той самий шлях
на https://parrotschool.com.ua. Повна копія старого сайту — дзеркальний бекап у власника (git clone --mirror, 08.12.2026).
