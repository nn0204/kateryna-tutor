# Сайт-візитка: Катерина, репетитор 1–4 класів

Статичний сайт (один `index.html`), без збірки. Створено в KitLite.

## Публікація на GitHub Pages
1. Settings → Pages → Source: Deploy from a branch → `main` / root → Save.
2. Через 1–2 хвилини сайт з'явиться на `https://nn0204.github.io/kateryna-tutor/`.

## Після публікації замінити адресу
Замінити `https://nn0204.github.io/kateryna-tutor/` на справжню адресу у файлах
`index.html`, `robots.txt`, `sitemap.xml`:

    sed -i 's#https://nn0204.github.io/kateryna-tutor/#https://СПРАВЖНЯ-АДРЕСА/#g' index.html robots.txt sitemap.xml

## Google
1. Відкрити Google Search Console, додати сайт (Prefix URL).
2. Надіслати `sitemap.xml`.
3. У «Перевірка URL» натиснути «Запросити індексацію».
Також створити безкоштовний профіль у Google Business Profile (послуга онлайн), якщо Катерина погодиться.

## Перед публікацією підтвердити з Катериною
Ціну, телефон, фото, місто (чи лише онлайн), відгуки (їх ще немає). Див. коментар на початку `index.html`.
