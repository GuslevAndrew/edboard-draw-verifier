# EdBoard Draw Verifier · 1.0

[Відкрити програму](https://guslevandrew.github.io/edboard-draw-verifier/) · [Завантажити index.html](https://raw.githubusercontent.com/GuslevAndrew/edboard-draw-verifier/main/index.html) через «Зберегти як».

## Як перевірити

1. До ефіру збережіть оригінальний CSV, опубліковані SHA-256 та номер майбутнього раунду Quicknet, а також цю версію програми. Звірте їх з окремо збереженою копією спостерігача.
2. Виберіть CSV, вставте збережену суму та вкажіть погоджений раунд. Завантажте його кнопкою або вставте JSON з https://api.drand.sh/v2/beacons/quicknet/rounds/42 (замініть 42 потрібним номером). Для автономної роботи збережіть відповідь заздалегідь після появи раунду.
3. Завантажте JSON протоколу або введіть переможця, далі три номери резерву по порядку. Натисніть «Звірити з протоколом». Якщо є розбіжність, збережіть усі вхідні файли й повідомте організатора. Не підбирайте інший раунд.

Навчальний приклад містить п’ять вигаданих номерів і справжній раунд 42. Підпис перевіряється локально. Лише кнопка отримання раунду звертається до мережі drand. Перевірка підтверджує розрахунок за наданими даними. Вона не встановлює повноту списку або час його публікації.

## EdBoard-v1 · independent reproduction

Save the original registry, its published digest and the agreed Quicknet round before the event. Use the exact file, including the final newline. Run index.html locally. The demo uses fictional numbers 1000000001 through 1000000005 and signed Quicknet round 42. Expected order of the top four is 1000000001, 1000000005, 1000000004, 1000000003.

- Registry bytes are ASCII, header `number`, LF after each line, unique sorted 10-digit IDs, minimum four entries.
- H is lowercase hex SHA-256 of those bytes. Validate Quicknet round and BLS signature against the pinned Quicknet public key. R is lowercase hex SHA-256 of signature bytes.
- Sort ascending by SHA-256 of UTF-8 `EdBoard-v1|H|round|R|number` after substitution, decimal round without padding, no spaces or newline. Break ties by ascending ID. The first four entries give the winner and ordered reserves.
- The first script embeds @noble/curves 1.9.7 and dependencies with licenses. The second script contains the application. [Quicknet metadata](https://api.drand.sh/v2/beacons/quicknet/info).
- SHA-256 of this release's index.html is `085c87918b8966dd688de962a210e2de5c84ac130c3b37ef0724200d16f16715`. Archive an independently obtained copy before each event.
