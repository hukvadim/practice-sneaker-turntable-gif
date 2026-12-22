# AGENTS.md — Кросівок, що обертається, для сторінки товару

Завдання DevGuide: https://devguide.com.ua/practice/sneaker-turntable-gif · starter v1.0.0 · категорія: 3d

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `loop`: Кросівок робить повний плавний оберт без стрибка на стику.
- `light`: Світле однорідне тло, м’яка тінь; форму видно з усіх боків.
- `video`: MP4 відповідає розмірам і тривалості без чорних полів.
- `webp`: WebP зациклений і вкладається в обмеження ваги.
- `framing`: Кросівок не обрізається у жодній позиції.
- `scene`: Сцена Blender відтворює анімацію, обидва файли відкриваються локально.

Паспорт: `task.slug` = `sneaker-turntable-gif`, `task.version` = `1.0.0`.
