# Журнал реализации

Новые записи — **сверху**. Агент в начале работы читает только верхнюю запись. Запись — не длиннее 12 строк; подробности — в коммитах.

## Шаблон записи

```markdown
### ГГГГ-ММ-ДД — S1.03 Токены, Tailwind, шрифты — готова | в работе | заблокирована
- **Сделано:** что именно, одной-тремя строками.
- **Файлы:** главные изменённые файлы.
- **Проверка:** команда → результат (например, `npm run build` → ok; `pytest` → 24 passed).
- **Отклонения от плана и решения:** что сделано не так, как написано в задаче, и почему.
- **Где остановился:** для задачи «в работе» — что осталось.
- **Следующий шаг:** ID следующей задачи.
- **Вопросы пользователю:** — или список.
```

---

### 2026-12-06 — Тема только системная, оглавление на телефоне — готова
- **Сделано:** кнопка темы убрана (решение пользователя): тёмная тема — один блок `@media (prefers-color-scheme: dark)` в tokens.css, без `data-theme` и `localStorage`. Оглавление: столбец номеров по самому длинному номеру курса (`--toc-n`: 2em у «1.1», 2.6em у «III.13»); разделы урока — на линии под названием урока, текущий — синей чертой на ней; подсветка наведения — только `@media (hover: hover)` (на телефоне залипала); текущий урок — жирным 600 без фона (просьба пользователя).
- **Файлы:** src/design-system/tokens/{tokens.css,read.ts}; src/layouts/BaseLayout.astro; src/client/layout.ts; src/components/layout/{SiteHeader,Toc}.astro; src/styles/layout.css; тесты тем — через `emulateMedia`.
- **Проверка:** lint, check, Vitest 908 passed; e2e layout, know, pedagogy, lesson-v1, ml-basics-review (axe, обе темы); скриншоты 390 и 1440, обе темы; контраст разделов --ink-3 на --paper-2: 4.8 и 6.8.
- **Следующий шаг:** —
- **Вопросы пользователю:** —

### 2026-12-04 — Пилоты отменены, деплой подтверждён, CI снова зелёный — готова
- **Сделано:** S2.14 → `[-]` (новый статус «отменена»), пилот из S7.07 и «Сейчас» убран — курс для личного пользования (решение пользователя). Деплой: «Workers Builds» на `main` (24075c8) зелёная. e2e: три теста ждали значения до S7.11/S7.13 («Около 50» → «Около 125 минут», «52 уроков» → «52 обязательных», полное имя курса → «Основы ML»). Еженедельная проверка: ncu поднимал pyodide 314.0.7 → 314.0.8, а версия закреплена в `src/python/version.ts` — `--reject pyodide`.
- **Файлы:** docs/implementation/PLAN.md, README.md; scripts/check_consistency.py; tests/e2e/{know,lesson-v1,pedagogy}.spec.ts; .github/workflows/weekly.yml.
- **Проверка:** `npm run build` → ok; Playwright по трём файлам → 30 passed; `check_consistency.py` → ошибок нет.
- **Следующий шаг:** заголовки COOP/COEP на живом сайте (S1.13, пользователь); этапы 8–9 — после разрешения.
- **Вопросы пользователю:** —

### 2026-11-19 — S7.13 Аудит: мелочи интерфейса и расхождения с карточками — готова
- **Сделано:** отступ внутри карточек ML-виджетов; «Опирается на»: курс — коротким именем из каталога, всегда отдельной строкой; главная поясняет «52 из 54» (2 урока по желанию); карточки 1.2–1.6 — абзац «Как сделано в уроке» (перетаскивание вместе с ползунками, текстовый вывод ячеек, одномерная игра, C=1e12); «Время:» в карточках программы теперь синхронизирует и проверяет scripts/estimate_time.py.
- **Проверка:** check, lint, build, check_consistency; скриншоты виджета, «Опирается на» и каталога — 1440 и 390, обе темы; полный e2e — перед слиянием.
- **Отклонения от плана и решения:** выбрал «название курса всегда под ссылкой»: короткое имя курса и номер одной строкой читаются лучше, чем перенос там, где кончилось место.
- **Следующий шаг:** пилот курса (пользователь); этапы 8–9 — только после разрешения.
- **Вопросы пользователю:** —

### 2026-11-19 — S7.12 scikit-learn в ячейках «Основ ML» — готова
- **Сделано:** scikit-learn 1.8 (Pyodide) раздаётся со своего домена и грузится только в ячейке с импортом (`PY_LAZY_PACKAGES`, воркер смотрит импорты видимого кода и верхнего уровня служебного); в уроках 1.1–1.6 — ячейки «сверьте с библиотекой» с предсказанием до запуска; данные урока 1.1 вынесены в регион data.
- **Проверка:** pytest (test_sklearn_cells); e2e: lesson-ml-1-1…1-6, sklearn-cells, python, ml-basics-review, ml-drag — 104 + 5 passed; первый запуск ячейки сверки в 1.2 — 7.1 с, первая ячейка NumPy sklearn не тянет.
- **Отклонения от плана и решения:** штраф отключаем `C=1e12`, а не `C=np.inf`: scikit-learn 1.8 печатает на него предупреждение; вывод ячеек — совпадение с допуском (True), чтобы не зависеть от версии; часы модуля 1 стали 5–8, «Основы ML» — 22–32 с проектами.
- **Следующий шаг:** S7.13.
- **Вопросы пользователю:** —

### 2026-11-19 — S7.10 Аудит: итоговые проверки и генераторы — готова
- **Сделано:** тест-аудит всех генераторов (src/lib/exercises/audit.test.ts); итоговая II.5 — выбор одной функции из трёх вместо «да / нет»; prob.independence-check — три варианта; prob.jensen — 8 функций, урок III.5 снова просит 6 вариантов; отзыв на неверный числовой ответ больше не печатает верное число и не приписывает ученику одну ошибку — «частая ошибка: …» (20 генераторов); короткие ответы у ml.lms-update (целый x, шаг 0.1 или 0.2) и ml.shrink-orth; без «e^{-0}».
- **Проверка:** vitest 908; validate, build, check, lint; e2e уроков II, III, 1.1–2.5, упражнений и диагностики — 120 passed; скриншоты итоговых II.5 и III.5.
- **Отклонения от плана и решения:** итоговая III.5 — prob.ev-var, а не prob.jensen (так в уроке); Йенсен проверяется в упражнении 3.
- **Следующий шаг:** S7.12.
- **Вопросы пользователю:** —

### 2026-11-19 — S7.11 Время уроков по фактическому объёму — готова
- **Сделано:** пользователь выбрал «честные часы». scripts/estimate_time.py оценивает урок по объёму (текст 110 слов/мин, строчные формулы, <Formula> 3, задача 4, итоговая 3, задача набора 2, виджет 6, ячейка 5, лабораторная 45) и переписывает minutes уроков и hours модулей (0.85–1.2 суммы); check_consistency.py ловит расхождение.
- **Итог:** уроки 30–130 минут (было 90–180); математика 41–68 ч (было ≈ 106–128), «Основы ML» 7–13 ч уроков + 14–18 ч проектов = 21–31 ч (было 38–46). Обновлены docs/program (README, модули, catalog.md, ml-basics), 00-project.md, вопрос 2 в analysis.md.
- **Проверка:** estimate_time --check, check_consistency, validate, vitest, ruff — ok.
- **Отклонения от плана и решения:** игры по ссылкам — дополнительная практика, в часы не входят; курсы без написанных уроков (этапы 8–9) сохраняют плановые часы; название урока 0.1 «Регрессия руками за 15 минут» оставлено — оно о самой регрессии, урок с задачами — 30 минут.
- **Следующий шаг:** S7.10.
- **Вопросы пользователю:** —

### 2026-11-16 — Влито в main: этап 7 (S7.02–S7.08) и аудит S7.09; старый виджет threshold удалён
- **Сделано:** пользователь поручил решить самому и смержить: виджет `src/widgets/ml/threshold` и страница /demo/threshold/ удалены (в уроках — threshold-lab; тест игры «Цена ошибки» — tests/e2e/error-cost.spec.ts); при слиянии с main взят его playwright.config.ts (сам находит /opt/pw-browsers/chromium) вместо переменной PW_CHROMIUM_PATH.
- **Проверка:** см. описание PR #40: pytest, nbmake, vitest, ruff, validate, check, lint, check_consistency, полный e2e.
- **Следующий шаг:** S7.10, затем S7.12, S7.13.
- **Вопросы пользователю:** S7.11 (часы уроков); пилот курса.

### 2026-11-16 — S7.07 Ревью курса «Основы ML» — готова (пилот — за пользователем)
- **Сделано:** сквозной e2e ml-basics-review (14 страниц × 2 темы × 1440/390: axe, нет горизонтальной прокрутки) — нарушений нет; автоматический проход content-review по 11 урокам — критичного нет; `_kit/DragHandle` (захват указателя, зона касания 44 px, aria-hidden — ползунок остаётся путём для клавиатуры); перетаскивание в 1.3 (точка запроса LWR), 1.4 (граница за две точки, `lineThrough` с тестом), 1.5 (концы стрелок θⱼ, выбирают класс).
- **Проверка:** vitest 767; e2e ml-basics-review 56 passed, ml-drag 6 passed, lesson-ml-1-3/1-4/1-5 зелёные; скриншоты виджетов.
- **Отклонения от плана и решения:** уроки уже проходили content-review при написании, поэтому полный ручной пересмотр 190 КБ текста не повторялся — только автоматические проверки и выборочные места; ползунки не убраны, а дополнены перетаскиванием (рисунок — role="img", ручка недоступна скринридеру).
- **Следующий шаг:** S7.08 — сводка этапа и PR после согласия.
- **Вопросы пользователю:** пилот курса; открыть PR этапа 7 в main?

### 2026-11-16 — Техдолг: ruff в CI, Playwright в облачном контейнере — готово
- **Сделано:** ruff.toml в корне (явный набор правил, code/ и scripts/; ноутбуки и фикстуры исключены), старые ошибки исправлены (импорты, collections.abc, лишние noqa, `_ = test.X`), осознанные исключения помечены noqa с причиной; шаг «Линтер Python» в ci.yml, ruff==0.16.9 в dev-зависимостях; PW_CHROMIUM_PATH в playwright.config.ts (коммит S7.05).
- **Проверка:** ruff check . → All checks passed; pytest; vitest 766.
- **Отклонения от плана и решения:** export_widget_data.py: noqa E402 нужны (импорты после sys.path), ruff их не считает лишними; старый виджет threshold используется только на /demo/threshold/ (в уроках — threshold-lab) — решение об удалении за пользователем.
- **Вопросы пользователю:** удалить старый виджет threshold и страницу /demo/threshold/?

### 2026-11-16 — S7.L2 Режимы «λ» и «финал» игры «Переобучи, если сможешь» — готово; блок S7.L2 закрыт
- **Сделано:** /games/overfit-lambda/ (20 признаков, L2 или L1 и λ по валидации; уровни: плотная истина, 2 из 20, мало данных, чистый шум → константа ȳ, решите сами) и /games/overfit-final/ (отложенная часть или 5-кратная CV, тест один раз и конец уровня; много данных, 40 объектов, константа и шум, решите сами); ссылки из уроков 2.3 и 2.4; нажатые переключатели — синей ручкой.
- **Проверка:** vitest 766 (KKT лассо, нулевой градиент гребневой, L1 выигрывает на разреженной истине, L2 на плотной, бот по валидации и CV проходит любой уровень); e2e overfit-modes с клавиатуры и axe — 4 passed; скриншоты 1440 и 390, обе темы.
- **Отклонения от плана и решения:** режимы — отдельные игры на движке, как «облако»; порог финала — не хуже 5 % от выбора по CV (а не от лучшей на сетке: иначе честный выбор проваливался в 1 из 5 партий); x финала — сетка со сдвигом, чтобы полином не «улетал» на пустых краях; после провала можно начать уровень заново — данные те же.
- **Следующий шаг:** S7.07 — ревью курса.
- **Вопросы пользователю:** —

### 2026-11-16 — S7.L2 Уроки 2.1 и 2.4 на Bank Marketing — готово (пункт блока)
- **Сделано:** ячейка 2.1 — 10 000 настоящих звонков, 8 признаков до звонка (без длительности), случайное разбиение 7000/3000; ячейка 2.4 и виджет «Фолды» — отклики настоящих звонков; текст и атрибуция (CC BY 4.0) обновлены; воркер Pyodide подкладывает `data/*.csv` из `/data/` сайта; mlf.datasets.bank_calls удалён.
- **Новые числа:** 2.1 — константа 88.4 %, модель 89.5 %, полнота 0.19, AUC 0.74, цена при t* = 0.05 — 12 040 против 26 955; 2.4 — фолды 1, 2, 3, 6, 9 против 5, 4, 4, 4, 4.
- **Проверка:** pytest; e2e lesson-ml-2-1 и lesson-ml-2-4 (ячейки в Pyodide) — 8 passed; build.
- **Отклонения от плана и решения:** подвыборка упорядочена по времени, поэтому разбиение в 2.1 — случайное; кривая надёжности на настоящих данных шумит в дальних корзинах — так и написано в тексте; seed примеров стратификации выбран, чтобы разброс по фолдам был нагляден.
- **Следующий шаг:** режимы игры S7.L2.
- **Вопросы пользователю:** —

### 2026-11-16 — S7.05 Проект P1, S7.06 Проект P2 — готовы
- **Сделано:** ноутбуки p1_house_prices (King County: разбиение по домам, LMS с нуля, признаки, LWR, срезы) и p2_bank_marketing (утечка длительности, Ньютон против sklearn, L1/L2 по CV, порог по прибыли, калибровка Платта); в mlf.project — split(groups=, stratify=), check_scaling, check_units, check_features, average_precision, brier, final(extra=); страницы /projects/p1-house-prices/ и /projects/p2-bank-marketing/; длительность проекта — в часах; PW_CHROMIUM_PATH в playwright.config.ts (техдолг: браузер 1243 в облачном контейнере).
- **Пороги по бейзлайну:** P1 — этап 3 ≤ 85 % RMSE этапа 1 (200 000 → 127 000 $), тест ≤ 160 000 $ (эталон 121 000 $, сырая линейная 192 000 $ не проходит); P2 — PR-AUC на валидации ≥ 0.37, на тесте ≥ 0.35 (эталон 0.41, с утечкой было бы 0.56, случайная 0.117).
- **Проверка:** pytest (test_project_p1, test_project_p2: числа текста, заготовка ученика падает, подложенные утечки ловятся); nbmake по всем ноутбукам; validate, build, check, vitest.
- **Отклонения от плана и решения:** P2 сделан до режимов игры S7.L2 (проекту они не нужны); финальная модель P2 обучена только на обучающей части, чтобы порог с валидации к ней подходил; затраты 5 € и выгода 60 € — наши допущения.
- **Следующий шаг:** уроки 2.1 и 2.4 на подвыборке Bank Marketing, затем S7.L2.
- **Вопросы пользователю:** —

### 2026-11-16 — S7.02 Данные курса и лицензии — готова
- **Сделано:** ADR 0006: P2 — Bank Marketing (UCI, CC BY 4.0, bank-full, 45 211 звонков), P1 — King County House Sales (OpenML 42092, CC0, 21 613 продаж) вместо California Housing (решение пользователя 16.11.2026); scripts/fetch_datasets.py качает источники, сверяет sha256 и собирает файлы; загрузчики mlf.datasets.bank_marketing(), house_sales(), as_frame() читают mlf/data/*.csv.gz без интернета и проверяют sha256; подвыборки по 10 000 строк в public/data/.
- **Файлы:** docs/adr/0006-ml-datasets.md, code/mlf/datasets.py, code/mlf/data/, scripts/fetch_datasets.py, public/data/, code/tests/test_datasets_real.py; программа P1, P2 и каталог.
- **Проверка:** pytest → 492 passed, 1 skipped (as_frame без pandas); fetch_datasets.py --check → ok; check_consistency → ошибок нет.
- **Отклонения от плана и решения:** «кэш» не нужен — полные наборы лежат в пакете mlf (0.5 и 0.7 МБ gzip), ноутбуки не ходят в сеть; срезы ошибок P1 — по почтовому индексу и классу постройки.
- **Следующий шаг:** S7.05 — проект P1 на King County.
- **Вопросы пользователю:** —
### 2026-11-15 — S7.09 Аудит реализации; точность и допуски числовых ответов — готова
- **Сделано:** независимая проверка всего сделанного (список из 16 находок — `AUDIT-2026-11-15.md`); исправлено: подпись точности под числовым полем и допуск не шире четверти ответа (раньше округлённый до сотых ответ получал «Пока нет», а ноль и типичная ошибка засчитывались), повтор вариантов в `la.kernel-vector`, ссылка на несуществующий урок V.5 в II.9, запуск e2e (образ сессии несёт chromium-1243, все тесты падали на запуске браузера); в план добавлены S7.10–S7.13, у S7.05 и S7.06 записана зависимость от S7.02
- **Файлы:** src/lib/exercises/check.ts, src/components/pedagogy/Exercise.astro, src/lib/exercises/exercises.test.ts, src/lib/exercises/generators/la.ts, playwright.config.ts, docs/implementation/AUDIT-2026-11-15.md, PLAN.md
- **Проверка:** validate, lint, check, build → ok; vitest 715; pytest → ok; check_consistency → ok; e2e → 1114 passed, 414 skipped (визуальные — только в CI); скриншот числовой задачи урока 1.4
- **Отклонения от плана и решения:** правило «знаю с любой попытки и с подсказками» не менялось — оно записано в conventions/pedagogy.md; ветка — та, что назначает среда сессии
- **Следующий шаг:** S7.10, затем S7.12, S7.13, затем итоговая проверка модуля 1 (S7.L1).
- **Вопросы пользователю:** S7.11 — уроки заявляют в среднем 135 минут при объёме на 30–50: пересчитать часы или дописывать уроки? S7.02 — разрешить в сетевой политике archive.ics.uci.edu и www.openml.org (наборы для проектов P1 и P2).

### 2026-11-15 — L-ml-basics-2.5 Кривые обучения, анализ ошибок и утечки; итоговая проверка модуля 2 — готовы
- **Сделано:** урок (4 цикла, формула f.ols-train-test-gap, 3 упражнения, итоговая ml.slice-gain); виджет «Кривые обучения» (src/widgets/ml/learning-curves: диагноз кнопкой, лечение — n ×2, степень +2, λ ×10); игра «Найди утечку» (src/games/find-leak, 5 уровней); генератор ml.slice-gain; понятие ml.ml-practice; ячейка ml_basics/ml_practice.py (кривые как learning_curve, срезы, абляция, утечка «цена за м²»); итоговая проверка модуля 2 — ExerciseSet из 14 задач в конце урока 2.5.
- **Проверка:** validate, lint, check, build, vitest 755, pytest, check_consistency, e2e lesson-ml-2-5 и вся раскладка и axe на телефоне, скриншоты 1440 и 390.
- **Отклонения от плана и решения:** незакоммиченная первая версия урока пропала при пересоздании контейнера — восстановлена; в игре нет чисел «качества после переобучения» — исходы описаны словами, чтобы не выдумывать результаты; ячейка — на синтетических «Квартирах», без Bank Marketing (S7.02).
- **Следующий шаг:** режимы «λ» и финальный игры «Переобучи, если сможешь» (S7.L2), затем S7.05 — проект P1 (ждёт S7.02).
- **Вопросы пользователю:** S7.02 — доступ к наборам данных и решение по California Housing.

### 2026-10-26 — L-ml-basics-2.4 Выбор модели и кросс-валидация — готов
- **Сделано:** урок (3 цикла, формулы f.selection-optimism и f.ridge-loo, 4 упражнения, итоговая ml.cv-se); виджет «Фолды» (src/widgets/ml/folds: k = 2, 5, 10, n, ошибки фолдов ± SE против отложенной части, стратификация звонков); генератор ml.cv-se; понятие ml.model-selection; ячейка ml_basics/cross_val.py (k фолдов, стратификация, правило одной SE, утечка при отборе признаков) со сверкой с cross_val_score и StratifiedKFold
- **Файлы:** content/courses/ml-basics/evaluation/model-selection.mdx, content/formulas/ml/{selection-optimism,ridge-loo}.yaml, src/widgets/ml/folds/, code/snippets/ml_basics/cross_val.py, code/tests/test_cross_val.py
- **Проверка:** validate, lint, check, build, vitest, pytest, check_consistency, e2e lesson-ml-2-4, скриншоты 1440 и 390
- **Отклонения от плана и решения:** финальный режим игры не сделан — добавлен пунктом в S7.L2; GridSearchCV и вложенная кросс-валидация описаны в тексте, в ячейке не считаются (sklearn в браузере не грузится); стратификация — на 60 синтетических звонках вместо Bank Marketing (S7.02)
- **Следующий шаг:** L-ml-basics-2.5 — кривые обучения, анализ ошибок и утечки.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-2.3 Регуляризация: L2 и L1 — готов
- **Сделано:** урок (4 цикла, формулы f.ridge-closed-form, f.lasso-soft-threshold, f.lasso-coordinate-step, 3 упражнения, итоговая ml.shrink-orth); виджет «Путь регуляризации» (src/widgets/ml/reg-path: круг и ромб ограничения на плоскости двух весов, путь пяти весов и RMSE от lg λ, см² без стандартизации); генератор ml.shrink-orth; понятие ml.lasso; ячейка ml_basics/regularization.py (гребневая центрированием, лассо покоординатным спуском) со сверкой с Ridge, Lasso, lasso_path
- **Файлы:** content/courses/ml-basics/evaluation/regularization.mdx, content/formulas/ml/{ridge-closed-form,lasso-soft-threshold,lasso-coordinate-step}.yaml, src/widgets/ml/reg-path/, code/snippets/ml_basics/regularization.py, code/tests/test_regularization.py
- **Проверка:** validate, lint, check, build, vitest, pytest, check_consistency, e2e lesson-ml-2-3, скриншоты 1440 и 390
- **Отклонения от плана и решения:** f.penalty-constraint не заведена: эквивалентность штрафа и ограничения показана виджетом и сослана на II.8; режим «λ» игры не сделан — урок ссылается на ручку λ в базовой игре IV.7 (нужна задача: уровни с L1 и разреженной истиной); ограничение — ползунок, а не перетаскивание
- **Следующий шаг:** L-ml-basics-2.4 — выбор модели и кросс-валидация.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-2.2 Смещение и разброс — готов
- **Сделано:** урок (4 цикла, формулы f.prediction-error-decomposition (из IV.7), f.ols-variance-trace, f.mc-bias-inflation, 4 упражнения, итоговая ml.ols-variance); виджет «Облако моделей» (src/widgets/ml/model-cloud: 100 полиномов, h̄, гистограмма ĥ(x₀), столбик разложения, U по степени); игра «Переобучи, если сможешь: облако» (src/games/overfit-cloud, 4 уровня); polyFitMoments в src/lib/math/poly.ts (O(n·d)); генератор ml.ols-variance; понятие ml.bias-variance; ячейка ml_basics/bias_variance.py со сверкой с make_pipeline(PolynomialFeatures, LinearRegression)
- **Файлы:** content/courses/ml-basics/evaluation/bias-variance.mdx, content/formulas/ml/{ols-variance-trace,mc-bias-inflation}.yaml, src/widgets/ml/model-cloud/, src/games/overfit-cloud/, code/snippets/ml_basics/bias_variance.py, code/tests/test_bias_variance.py
- **Проверка:** validate, lint, check, build, vitest 733, pytest, check_consistency, e2e lesson-ml-2-2 и overfit, скриншоты 1440 и 390
- **Отклонения от плана и решения:** f.bias-variance-point не заведена — переиспользована f.prediction-error-decomposition из IV.7 (тот же вывод); режим «Облако» — отдельная игра /games/overfit-cloud/ с общим движком, а не режим старой; x₀ — ползунок, а не перетаскивание
- **Следующий шаг:** L-ml-basics-2.3 — регуляризация: L2 и L1.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-2.1 Метрики классификации — готов
- **Сделано:** урок (4 цикла, формулы f.f1-counts, f.auc-pairs, f.precision-prevalence, f.cost-threshold, f.brier-proper, 4 упражнения, итоговая ml.precision-prevalence); виджет «Порог: кривые и цена» (src/widgets/ml/threshold-lab: гистограммы, ROC, PR, стоимость, надёжность, φ, цены, искажение s³); метрики в src/lib/math/classification.ts (aucRanks, prPoints, averagePrecision, brier, reliability, f1); набор mlf.datasets.bank_calls; генераторы ml.precision-prevalence, ml.cost-threshold; понятие ml.classification-metrics; ячейка ml_basics/metrics.py со сверкой с sklearn.metrics до 1e-12
- **Файлы:** content/courses/ml-basics/evaluation/classification-metrics.mdx, content/formulas/ml/{f1-counts,auc-pairs,precision-prevalence,cost-threshold,brier-proper}.yaml, src/widgets/ml/threshold-lab/, code/snippets/ml_basics/metrics.py, code/tests/test_classification_metrics.py
- **Проверка:** validate, lint, check, build, vitest 724, pytest, check_consistency, e2e lesson-ml-2-1, error-cost, threshold, скриншоты 1440 и 390
- **Отклонения от плана и решения:** Bank Marketing недоступен (S7.02): ячейка — на синтетических «звонках банка» mlf.datasets.bank_calls с ~11 % откликов; новый виджет threshold-lab рядом со старым threshold (тот остаётся на /demo/threshold/); кривая надёжности видна всегда, а не только после искажения
- **Следующий шаг:** L-ml-basics-2.2 — смещение и разброс.
- **Вопросы пользователю:** —

### 2026-10-26 — S7.L1 Итоговая проверка модуля 1 — готова
- **Сделано:** ExerciseSet из 14 задач в конце урока 1.6: 10 генераторов уроков 1.1–1.6 и 4 задачи с выбором (шаг за порогом, разделимые данные, LogisticRegression() по умолчанию, выбор модели для счётчика). Блок S7.L1 — [x].
- **Проверка:** validate, build, e2e lesson-ml-1-6 (14 задач, код в тексте).
- **Отклонения от плана и решения:** типы «вывод по шагам» и «код» из карточки не вошли — в ExerciseSet нет шаговых и кодовых задач; выводы проверяются формулами уроков, код — ячейками.
- **Следующий шаг:** S7.L2 — уроки модуля 2 «Оценка и обобщение».
- **Вопросы пользователю:** S7.02 — доступ к наборам данных и решение по California Housing (нужно для проекта P1).

### 2026-10-26 — L-ml-basics-1.6 Обобщённые линейные модели — готов
- **Сделано:** урок (4 цикла, формулы f.glm-poisson и f.glm-gradient, 3 упражнения, итоговая ml.poisson-predict); виджет «Конструктор GLM» (src/widgets/ml/glm-builder: 4 распределения, таблица семейства, E[y|x] и p(y|x), неканонический отклик у Пуассона); набор mlf.datasets.ad_views (просмотры объявлений); генератор ml.poisson-predict; понятие ml.glm; ячейка ml_basics/glm.py со сверкой с PoissonRegressor(alpha=0)
- **Файлы:** content/courses/ml-basics/linear-models/glm.mdx, content/formulas/ml/glm-*.yaml, src/widgets/ml/glm-builder/, code/snippets/ml_basics/glm.py, code/tests/test_glm.py, code/mlf/datasets.py
- **Проверка:** validate, lint, check, build, vitest 712, pytest, check_consistency, e2e lesson-ml-1-6, скриншоты 1440 и 390
- **Отклонения от плана и решения:** наведение на x заменено ползунком «запрос x»; у категориального веса оптимальные, без ползунков (шести весов слишком много); в ячейке нет графика — текстовый вывод
- **Следующий шаг:** итоговая проверка модуля 1 (ExerciseSet).
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-1.5 Перцептрон и многоклассовая классификация — готов
- **Сделано:** урок (4 цикла, формулы f.softmax-binary и f.softmax-gradient, 4 упражнения, итоговая ml.softmax-prob); виджеты «Перцептрон» (src/widgets/ml/perceptron: разделимая и неразделимая задачи, поправки по шагам и эпохам) и «Области классов» (class-regions: области argmax, сдвиг всех θ, резкость, оптимум); src/lib/math/softmax.ts; генераторы ml.softmax-prob, ml.perceptron-update; понятия ml.perceptron, ml.softmax; ячейка ml_basics/softmax.py со сверкой с Perceptron и LogisticRegression(C=np.inf)
- **Файлы:** content/courses/ml-basics/linear-models/perceptron-softmax.mdx, content/formulas/ml/softmax-*.yaml, src/widgets/ml/perceptron/, src/widgets/ml/class-regions/, code/snippets/ml_basics/softmax.py, code/tests/test_softmax.py
- **Проверка:** validate, lint, check, build, vitest 706, pytest, check_consistency, e2e lesson-ml-1-5, скриншоты 1440 и 390
- **Отклонения от плана и решения:** стрелки θ_j двигают ползунки выбранного класса, а не перетаскивание; режим перцептрона — отдельный виджет; предсказание «куда повернётся граница» — вопрос в тексте перед виджетом, а не шаг в виджете; сверка весов при одинаковом L2-штрафе (перевод C в λ) не сделана — только вероятности без штрафа
- **Следующий шаг:** L-ml-basics-1.6 — обобщённые линейные модели.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-1.4 Логистическая регрессия и метод Ньютона — готов
- **Сделано:** урок (4 цикла, формулы f.logistic-gradient, f.logistic-hessian и новая f.logistic-newton-irls, 5 упражнений, итоговая ml.logistic-prob); виджеты «Сигмоида над плоскостью» (src/widgets/ml/logistic-plane) и «Подъём против Ньютона» (ascent-newton); игра «Честная вероятность» (src/games/honest-probability, 4 уровня); src/lib/math/logistic.ts; генераторы ml.logistic-prob, ml.odds-factor; понятие ml.logistic-regression; ячейка ml_basics/logistic.py со сверкой с LogisticRegression(C=np.inf)
- **Файлы:** content/courses/ml-basics/linear-models/logistic-regression.mdx, content/formulas/ml/logistic-newton-irls.yaml, src/widgets/ml/logistic-plane/, src/widgets/ml/ascent-newton/, src/games/honest-probability/, code/snippets/ml_basics/logistic.py, code/tests/test_logistic.py
- **Проверка:** validate, lint, check, build, vitest 695, pytest, check_consistency, e2e lesson-ml-1-4 и lesson-bridge, скриншоты 1440 и 390
- **Отклонения от плана и решения:** границу двигают ползунки (направление, сдвиг, крутизна), а не перетаскивание концов; точки не перетаскиваются — кнопка «Выброс у метро»; игра одномерная (метки на высотах 0 и 1, сигмоида g(k(x − b))); в scikit-learn 1.9 penalty=None устарел — сверка через C=np.inf
- **Следующий шаг:** L-ml-basics-1.5 — перцептрон и многоклассовая классификация.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-1.3 Признаки, полиномы и LWR — готов
- **Сделано:** урок (4 цикла, формула f.lwr-solution, 5 упражнений, итоговая ml.lwr-weight); виджет «Гибкость модели» (src/widgets/ml/flexibility: полином и LWR, данные — mlf.datasets.metro_prices через export_widget_data); генераторы ml.lwr-weight, ml.feature-count; понятия ml.feature-map, ml.lwr; ячейка ml_basics/features_lwr.py со сверкой с PolynomialFeatures и LinearRegression(sample_weight)
- **Файлы:** content/courses/ml-basics/linear-models/features-lwr.mdx, src/widgets/ml/flexibility/, code/snippets/ml_basics/features_lwr.py, code/tests/test_features_lwr.py, code/mlf/datasets.py
- **Проверка:** validate, lint, check, build, vitest 678, pytest, check_consistency, e2e lesson-ml-1-3, скриншоты 1440 и 390
- **Отклонения от плана и решения:** данные — новый синтетический набор «цена м² от пути до метро» (у «Квартир» зависимость линейна); точка запроса — ползунок, а не перетаскивание; предел LWR проверяется при τ = 10⁵ мин на исходном признаке, а не 10³ на стандартизованном
- **Следующий шаг:** L-ml-basics-1.4 — логистическая регрессия и метод Ньютона.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-1.2 Линейная регрессия и LMS — готов
- **Сделано:** урок (4 цикла, 2 формулы f.lms-gradient и f.standardize-inverse, 5 упражнений, итоговая ml.step-scale); виджет «Спуск по линиям уровня» (src/widgets/ml/lms-path); уровни 6–7 «Квартиры» в игре «Порог расходимости»; генераторы ml.lms-update, ml.step-scale, ml.standardize-back; понятие ml.lms; ячейка ml_basics/lms.py со сверкой с LinearRegression и SGDRegressor
- **Файлы:** content/courses/ml-basics/linear-models/linear-regression-lms.mdx, src/widgets/ml/lms-path/, src/games/divergence/, code/snippets/ml_basics/lms.py, code/tests/test_lms.py, tests/e2e/lesson-ml-1-2.spec.ts
- **Проверка:** validate, lint, check, build, vitest 672, pytest, check_consistency, e2e lesson-ml-1-2/divergence/lesson-calc (32), скриншоты 1440 и 390
- **Отклонения от плана и решения:** старт виджета — кнопка «Другой старт» вместо щелчка; график J по эпохам в ячейке не рисуется (вывод — текст); проверка градиента печатает True/False: число конечных разностей в Pyodide отличается от CPython; заодно исправлена тень в .threshold__cm (линтер стилей)
- **Следующий шаг:** L-ml-basics-1.3 — признаки, полиномы и LWR.
- **Вопросы пользователю:** —

### 2026-10-26 — L-ml-basics-1.1 задача обучения: данные, модель, потери, обобщение — готов
- **Сделано:** урок ml-basics/linear-models/learning-problem: входная проверка (content/diagnostic-ml-basics.yaml, 12 задач; <Diagnostic bank> с отдельным ходом на банк), три цикла: постановка, цикл «разбиение — бейзлайн — модель — метрика», обобщение; формула f.constant-baseline (оценка снизу для медианы, тождество для среднего), генераторы ml.rmse-mae и ml.best-constant, виджет «Обучение и тест» (src/widgets/ml/train-test, src/lib/math/poly.ts), mlf.datasets.apartments_full, сниппет ml_basics/learning_problem.py с тестом против sklearn
- **Файлы:** content/courses/ml-basics/linear-models/learning-problem.mdx, content/diagnostic-ml-basics.yaml, content/formulas/ml/constant-baseline.yaml, src/widgets/ml/train-test/, src/lib/exercises/generators/ml.ts, code/snippets/ml_basics/learning_problem.py, code/tests/test_learning_problem.py
- **Проверка:** validate, lint, check, build, vitest 664, pytest (сверка с LinearRegression и sklearn.metrics), check_consistency, e2e lesson-ml-1-1 (ячейка в Pyodide), diagnostic, раскладка и axe ml11
- **Отклонения от плана и решения:** S7.L1 зависит от S7.02, но уроки модуля — на синтетических «Квартирах» (California Housing нужна только проекту P1), поэтому начаты; scikit-learn в браузере недоступен (CDN Pyodide закрыт сетевой политикой), сверка с sklearn — в code/tests, scikit-learn добавлен в dev-зависимости; генератор данных в ячейке урока продублирован (в браузере нет mlf), тест сверяет копию с mlf.datasets
- **Следующий шаг:** L-ml-basics-1.2 — линейная регрессия и LMS.
- **Вопросы пользователю:** —

### 2026-10-26 — S7.04 виджет «Порог классификатора» и игра «Цена ошибки» — готова
- **Сделано:** classification.ts и тесты против чисел урока 2.1 (34/10/50/206, точность 0.773, полнота 0.405, AUC 0.848, лучший порог 0.181 и цена 121); data.json виджета из генератора и тест в test_threshold.py; виджет на _kit, обёртка Threshold.astro, регистрация в lessonComponents; игра error-cost (кредиты, спам-фильтр, равная цена, скрининг, решите сами), бот, тесты свойств
- **Файлы:** src/lib/math/classification.ts, src/widgets/ml/threshold/, src/components/widgets/Threshold.astro, src/games/error-cost/, src/pages/games/error-cost.astro, src/pages/demo/threshold.astro, scripts/export_widget_data.py
- **Проверка:** vitest 660, lint, check, build, pytest (test_threshold), e2e threshold.spec.ts, раскладка и axe threshold, costgame
- **Отклонения от плана и решения:** функции классификации — в src/lib/math, а не в модели виджета: их использует и игра (границы ESLint); лучший порог игры — на сетке бегунка (шаг 0.005), чтобы бот и игрок выбирали из одного множества
- **Следующий шаг:** S7.L1 ждёт S7.02 (данные); без сети — уроки на синтетических данных по решению пользователя.
- **Вопросы пользователю:** —

### 2026-10-26 — S7.03 инфраструктура проектов — готова
- **Сделано:** code/mlf/project.py и тесты (подложенная утечка — чтение теста до финала, повторная финальная оценка — ловятся), демонстрационный проект на «Квартирах», шаблон отчёта, content/projects.yaml, src/pages/projects/[id].astro, ссылка со страницы «Основ ML»
- **Файлы:** code/mlf/project.py, code/tests/test_project.py, notebooks/src/projects/demo_apartments.py, notebooks/templates/project-report.md, content/projects.yaml, src/pages/projects/[id].astro
- **Проверка:** pytest (test_project), build_notebooks --solutions и nbmake всех лабораторных, vitest 654, check, lint, build, e2e project.spec.ts, раскладка и axe project
- **Отклонения от плана и решения:** демонстрационный проект — на синтетических «Квартирах»: настоящие наборы ждут S7.02 (сеть); эталон fit_ols отклоняет вырожденные XᵀX — нормальные уравнения на них не определены
- **Следующий шаг:** S7.04.
- **Вопросы пользователю:** —

### 2026-10-26 — S7.02 данные курса и лицензии — нужен пользователь
- **Сделано:** лицензии проверены по открытым источникам: Bank Marketing (UCI, Moro, Rita, Cortez 2014) — CC BY 4.0, распространять можно с указанием авторства; California Housing (StatLib, Pace и Barry 1997, перепись США 1990) — явной лицензии нет, источники просят ссылку на статью
- **Где остановился:** скачать наборы и записать контрольные суммы нельзя: сетевая политика среды отклоняет archive.ics.uci.edu, ndownloader.figshare.com, www.openml.org, lib.stat.cmu.edu (403 на CONNECT). ADR и загрузчики с суммами — после того, как домены разрешат; выдумывать суммы нельзя
- **Следующий шаг:** S7.03.
- **Вопросы пользователю:** разрешить в настройках сети среды домены archive.ics.uci.edu и ndownloader.figshare.com (или www.openml.org); решить, берём ли California Housing без явной лицензии (только со ссылкой на Pace и Barry) или заменяем синтетическими «Квартирами»

### 2026-10-26 — S7.01 каталог курсов на сайте — готова
- **Сделано:** content/catalog.yaml (узлы, рёбра сплошные и рекомендуемые, маршруты, проекты), геометрия src/lib/content/catalog-map.ts с тестом согласованности, src/pages/index.astro и src/client/catalog.ts, прогресс и пререквизиты на src/pages/[course]/index.astro, Prereqs на странице-заглушке урока
- **Файлы:** content/catalog.yaml, src/lib/content/catalog-map.ts, src/pages/index.astro, src/client/catalog.ts, src/pages/[course]/index.astro, src/pages/[course]/[module]/[lesson].astro, src/styles/layout.css
- **Проверка:** vitest 654, lint, check, validate, build, e2e catalog.spec.ts и know.spec.ts, раскладка и axe home, course, уроков
- **Отклонения от плана и решения:** стор отметок по LessonKey, общий для курсов, миграция ключей v1, курс в шапке и название курса у «Опирается на» уже были (S2.04, S3.02) — проверены e2e; вне маршрута узлы и строки приглушаются цветом, а не прозрачностью (контраст)
- **Следующий шаг:** S7.02.
- **Вопросы пользователю:** —

### 2026-10-26 — S5.04 шпаргалки — готова
- **Сделано:** логика src/lib/content/cheatsheet.ts (формулы и блоки pitfall из MDX), данные cheatsheet-data.ts (по модулям и разделам CS229 через компаньон), страницы src/pages/cheatsheet/, клиент src/client/cheatsheet.ts, стили @media print
- **Файлы:** src/lib/content/cheatsheet.ts, src/lib/content/cheatsheet-data.ts, src/pages/cheatsheet/, src/client/cheatsheet.ts, src/styles/layout.css
- **Проверка:** vitest 650, lint, check, build, e2e cheatsheet.spec.ts с page.pdf, раскладка и axe sheet
- **Отклонения от плана и решения:** ошибки урока (блоки pitfall) показываются, только если у его формул нет своих: иначе шпаргалка дублирует одно и то же
- **Следующий шаг:** Итог этапа 5.
- **Вопросы пользователю:** —

### 2026-10-26 — S5.03 компаньон к конспекту CS229 — готова
- **Сделано:** логика src/lib/content/companion.ts (разделы, адреса, формулы по разделу и подразделу, генератор итоговой проверки из MDX) и сборка данных companion-data.ts; страницы src/pages/cs229/; ExerciseSet получил prop intro; ссылка с /ready/
- **Файлы:** src/lib/content/companion.ts, src/lib/content/companion-data.ts, src/pages/cs229/, src/components/pedagogy/ExerciseSet.astro
- **Проверка:** vitest 648, lint, check, validate, build, e2e companion.spec.ts, раскладка и axe cs229
- **Отклонения от плана и решения:** разминка берёт генератор итоговой проверки урока из его MDX; уроки без генератора (V.2 — фрагменты) в разминку не идут; уроки курсов ML пока без текста — ссылки ведут на их страницы-заглушки
- **Следующий шаг:** S5.04.
- **Вопросы пользователю:** —

### 2026-10-26 — S5.02 карта готовности к курсам ML — готова
- **Сделано:** content/readiness.yaml (семь курсов ML), логика src/lib/progress/readiness.ts (диапазоны номеров, освежить, первая попытка задач V.2, согласование числительных), страница src/pages/ready.astro и клиент src/client/ready.ts; ссылка из итога V.2
- **Файлы:** content/readiness.yaml, src/lib/progress/readiness.ts, src/pages/ready.astro, src/client/ready.ts, src/styles/layout.css
- **Проверка:** vitest 645 (readiness.test.ts сверяет списки с README), lint, check, validate, build, e2e ready.spec.ts, раскладка и axe ready
- **Отклонения от плана и решения:** «Практикум» без списка: отдельной математики у него нет; курсы ML, нужные до курса, — строкой текста: их уроков на сайте ещё нет
- **Следующий шаг:** S5.03.
- **Вопросы пользователю:** —

### 2026-10-26 — L-V.2 итоговая проверка: математика в выводах ML — готов
- **Сделано:** урок bridge/math-in-ml: четыре раздела по курсам ML, 19 задач по восьми фрагментам банка S5.01 («найди ошибку», «восстанови строку», «какое правило») и итоговая проверка по обратному проходу; номера строк во «найди ошибку» — слева текстом (\tag наезжал на формулу на 390 px)
- **Файлы:** content/courses/foundations/bridge/math-in-ml.mdx, src/lib/content/fragments.ts, tests/e2e/lesson-bridge.spec.ts
- **Проверка:** validate, build, vitest, pytest, check_consistency, e2e V.2, раскладка и axe v2
- **Отклонения от плана и решения:** карта готовности по курсам — отдельная задача S5.02; в уроке — уроки для повторения в начале каждого раздела
- **Следующий шаг:** S5.02 — карта готовности к курсам ML.
- **Вопросы пользователю:** —

### 2026-10-26 — L-V.1 линейная регрессия тремя способами — проверка — готов
- **Сделано:** урок сделан в S2.06; проверен по определению готовности: цели карточки закрыты заданиями, проверка в каждом цикле, формулы f.residual-orthogonality, f.normal-equations, f.linreg-likelihood в реестре, лабораторная la/normal_equations, e2e и axe зелёные
- **Проверка:** validate, build, pytest
- **Отклонения от плана и решения:** игра «Подгони прямую» живёт в уроке 0.1; в V.1 её роль играет виджет FitLine — ссылка не добавлена
- **Следующий шаг:** L-V.2.
- **Вопросы пользователю:** —

### 2026-10-26 — S5.01 банк фрагментов для итоговой проверки V.2 — готова
- **Сделано:** фрагменты выводов из таблицы карточки V.2 — формулы f.logistic-gradient, f.logistic-hessian, f.glm-response, f.gda-mean, f.svm-dual, f.backprop-two-layer, f.em-jensen, f.pca-eigen с mutations у шагов; харнесс mlf проверяет, что каждая подложенная ошибка отличается от верного шага; новые виды проверки шага identity и bound (Йенсен не в ту сторону роняет тест); банк FRAGMENTS с курсом ML на фрагмент и сборщик задач fragmentTask; <Exercise fragment ask step mutation>
- **Файлы:** content/formulas/ml/, code/mlf/formulas.py, src/lib/content/fragments.ts, src/lib/content/schemas.ts, src/components/pedagogy/Exercise.astro
- **Проверка:** validate, lint, check, vitest 641 (fragments.test.ts), pytest (формулы фрагментов, test_step_mutation_equal_to_step_is_caught, test_reversed_jensen_is_caught)
- **Отклонения от плана и решения:** фрагменты — отдельные формулы реестра, а не правка выводов уроков: у шагов уроков свои формулировки; курс ML для карты готовности — в FRAGMENTS, уроки для повторения выводятся из обоснований шагов (понятие → урок)
- **Следующий шаг:** S5.L5.
- **Вопросы пользователю:** —

### 2026-10-26 — S4.L4 уроки модуля IV — готова
- **Сделано:** все уроки модуля IV и итоговая проверка модуля
- **Проверка:** validate, build, pytest, e2e модуля IV
- **Следующий шаг:** S5.01.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.8 доверительные интервалы и проверка гипотез ★ — готов
- **Сделано:** урок statistics/intervals-tests (три цикла: интервал по ЦПТ и бутстрэп, p-значение и ошибки I и II рода, множественные сравнения), игра «Покрой истину» (/games/cover-truth/: множитель z, 100 интервалов в залпе, покрытие по 4000 скрытым выборкам), формула f.familywise-error, генераторы stat.ci-mean, stat.p-value, stat.fwer, сниппет stats/intervals.py с тестом; итоговая проверка модуля IV (ExerciseSet из семи задач) — в конце урока IV.7
- **Файлы:** content/courses/foundations/statistics/intervals-tests.mdx, src/games/cover-truth/, content/formulas/stat/familywise-error.yaml, code/snippets/stats/intervals.py
- **Проверка:** validate, lint, build, check, vitest 628, pytest, check_consistency, e2e IV.7, IV.8, модульной проверки и обеих игр, раскладка iv8 и covergame (axe)
- **Отклонения от плана и решения:** итоговая проверка модуля стоит в IV.7, а не в ★ IV.8 — как в модуле II; граница объединения из f.familywise-error проверяется отдельным тестом, в выводе — только равенства
- **Следующий шаг:** S5.01 — банк фрагментов для итоговой проверки V.2.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.7 риск, обобщение, кросс-валидация — готов
- **Сделано:** урок statistics/risk-generalization (три цикла: риск и эмпирический риск, валидация и k-кратная кросс-валидация, шум + смещение² + разброс), игра «Переобучи, если сможешь» (/games/overfit/: степень и λ по валидации, скрытый тест), формула f.prediction-error-decomposition, генераторы stat.pred-error и stat.kfold, сниппет stats/cross_validation.py с тестом
- **Файлы:** content/courses/foundations/statistics/risk-generalization.mdx, src/games/overfit/, content/formulas/stat/prediction-error-decomposition.yaml, code/snippets/stats/cross_validation.py
- **Проверка:** validate, lint, build, check, vitest 624, pytest, check_consistency, e2e IV.7 и игры, раскладка iv7 и overfitgame (axe)
- **Отклонения от плана и решения:** обучающие x в игре — почти равномерная сетка, а степень ограничена 10: иначе выбор по валидации изредка давал модель, улетающую на краях
- **Следующий шаг:** L-IV.8★ — доверительные интервалы и проверка гипотез..
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.6 L-IV.6 — байесовский подход и MAP — готов
- **Сделано:** урок statistics/bayes-map (три цикла: априорное и апостериорное, MAP и сглаживание Лапласа, гауссово априорное = ridge), игра «Приор против монеты» (/games/prior-vs-coin/, уровень всегда проходим, ничья при большом n), формулы f.beta-map и f.ridge-map, генераторы stat.beta-update и stat.ridge-map, сниппет stats/bayes_map.py с тестом
- **Файлы:** content/courses/foundations/statistics/bayes-map.mdx, src/games/prior-vs-coin/, content/formulas/stat/beta-map.yaml, content/formulas/stat/ridge-map.yaml, code/snippets/stats/bayes_map.py
- **Проверка:** validate, lint, build, check, vitest 616, pytest, check_consistency, e2e IV.6 и игры, раскладка iv6 и priorgame (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-IV.7 — риск, обобщение, кросс-валидация.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.5 L-IV.5 — экспоненциальное семейство — готов
- **Сделано:** урок statistics/exponential-family (четыре цикла: форма семейства и сигмоида, таблица семейств, a' = E T и a'' = Var T, GLM и выпуклость), капстоун модуля — лабораторная stats/logistic_mle (logaddexp, градиент и гессиан, вогнутость, подъём против Ньютона), формула f.log-partition-moments, генераторы stat.natural-param и stat.log-partition, сниппет stats/expfam.py с тестом; харнесс mlf: гессиан по скалярному аргументу — число (тест на сломанный гессиан)
- **Файлы:** content/courses/foundations/statistics/exponential-family.mdx, notebooks/src/stats/logistic_mle.py, content/formulas/stat/log-partition-moments.yaml, code/mlf/formulas.py, code/snippets/stats/expfam.py
- **Проверка:** validate, lint, build, check, vitest 610, pytest, nbmake, check_consistency, e2e IV.5 и раскладка iv5 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-IV.6 — байесовский подход и MAP.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.4 L-IV.4 — многомерный MLE — готов
- **Сделано:** урок statistics/multivariate-mle (три цикла: трюк со следом и μ̂, Σ̂ рабочим примером и «найди ошибку», параметры GDA), формула f.mvn-mle (через матрицу точности, проверка gradient и solution по матрице), генераторы stat.cov-mle (матрица) и stat.gda-mle, сниппет stats/mvn_mle.py с тестом
- **Файлы:** content/courses/foundations/statistics/multivariate-mle.mdx, content/formulas/stat/mvn-mle.yaml, code/snippets/stats/mvn_mle.py
- **Проверка:** validate, lint, build, check, vitest 608, pytest, check_consistency, e2e IV.4 и раскладка iv4 (axe)
- **Отклонения от плана и решения:** «вывод по шагам с угасающими подсказками» сделан как рабочий пример (формула по шагам) → упражнение «соберите вывод» (order) → «найдите ошибку»: проверщик строк вывода не умеет log det
- **Следующий шаг:** L-IV.5 — экспоненциальное семейство.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.3 L-IV.3 — метод максимального правдоподобия — готов
- **Сделано:** урок statistics/mle (четыре цикла: правдоподобие, логарифм и максимум, нормальное, условное и совместное), игра «Машина правдоподобия» (/games/likelihood-machine/), лабораторная stats/mle_by_hand (перебор, подъём, нормальное, МНК как MLE), формулы f.poisson-mle и f.normal-variance-mle, генераторы stat.mle-family и stat.log-likelihood, сниппет stats/mle.py с тестом
- **Файлы:** content/courses/foundations/statistics/mle.mdx, src/games/likelihood-machine/, notebooks/src/stats/mle_by_hand.py, content/formulas/stat/poisson-mle.yaml, content/formulas/stat/normal-variance-mle.yaml, code/snippets/stats/mle.py
- **Проверка:** validate, lint, build, check, vitest 606, pytest, nbmake, check_consistency, e2e IV.3 и игры, раскладка iv3 и likegame (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-IV.4 — многомерный MLE.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.2 L-IV.2 — оценки: смещение, разброс, MSE — готов
- **Сделано:** урок statistics/estimators (три цикла: оценка как случайная величина, MSE = смещение² + дисперсия и сжатие, n или n − 1), игра «Тир оценок» (/games/estimator-range/, непринятая сдача не закрывает уровень), формулы f.mse-decomposition и f.variance-bias, генераторы stat.shrink-mse и stat.bessel, сниппет stats/estimators.py с тестом
- **Файлы:** content/courses/foundations/statistics/estimators.mdx, src/games/estimator-range/, content/formulas/stat/mse-decomposition.yaml, content/formulas/stat/variance-bias.yaml, code/snippets/stats/estimators.py
- **Проверка:** validate, lint, build, check, vitest 601, pytest, check_consistency, e2e IV.2 и игры, раскладка iv2 и rangegame (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-IV.3 — метод максимального правдоподобия.
- **Вопросы пользователю:** —

### 2026-10-26 — L-IV.1 L-IV.1 — выборка и описательная статистика — готов
- **Сделано:** урок statistics/descriptive (три цикла: выборка и статистика, центр — среднее и медиана, разброс — s, квантили, IQR), виджет «Перетащи выброс», формула f.mean-least-squares, генераторы stat.mean-median, stat.iqr, stat.outlier-shift (новый файл generators/stat.ts), сниппет stats/descriptive.py с тестом (каталог stats, а не stat: stat — модуль стандартной библиотеки)
- **Файлы:** content/courses/foundations/statistics/descriptive.mdx, src/widgets/stat/outlier/, content/formulas/stat/mean-least-squares.yaml, src/lib/exercises/generators/stat.ts, code/snippets/stats/descriptive.py, tests/e2e/lesson-stat.spec.ts
- **Проверка:** validate, lint, build, check, vitest 594, pytest, check_consistency, e2e IV.1 и раскладка iv1 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-IV.2 — оценки: смещение, разброс, MSE.
- **Вопросы пользователю:** —

### 2026-10-26 — S4.L3 None — готова
- **Сделано:** None
- **Следующий шаг:** S4.L4 — L-IV.1 — выборка, статистики, оценки.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.13 L-III.13 — энтропия, кросс-энтропия, KL; итоговая проверка модуля III — готов
- **Сделано:** урок information (три цикла: энтропия, кросс-энтропия и KL ≥ 0 через Йенсена, кросс-энтропия = правдоподобие и ★ ELBO), виджет «KL между двумя распределениями», капстоун модуля — лабораторная prob/naive_bayes_apartments (данные mlf.datasets.apartment_ads), формула f.cross-entropy-kl, генераторы prob.entropy, prob.kl, prob.log-loss, сниппеты information.py и naive_bayes.py с тестами, итоговая проверка модуля III (ExerciseSet из 13 задач); fmt показывает ∞; в «Скульпторе Σ» шаг ρ 0.01 — при |ρ| ≈ 0.9 шаг 0.05 не давал пройти порог
- **Файлы:** content/courses/foundations/probability/information.mdx, src/widgets/prob/kl-explorer/, notebooks/src/prob/naive_bayes_apartments.py, code/mlf/datasets.py, content/formulas/prob/cross-entropy-kl.yaml, code/snippets/prob/information.py
- **Проверка:** validate, lint, build, check, vitest 590, pytest, nbmake обеих лабораторных модуля, check_consistency, e2e III.13 и итоговой проверки модуля, раскладка iii13 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-IV.1 — выборка, статистики, оценки.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.12 L-III.12 — смеси и скрытые переменные — готов
- **Сделано:** урок mixtures-latent (три цикла: порождение через z и смесь ≠ сумма, ответственность и log-sum-exp, моменты смеси и EM), виджет «Смесь двух гауссиан и ответственности», формула f.responsibility, генераторы prob.mixture и prob.mixture-moments, сниппет mixture.py с тестом; исправлен eig2 в gauss2.ts: при ρ ≈ 0 и σ₁ < σ₂ собственный вектор терял точность (тест свойств падал на случайном seed)
- **Файлы:** content/courses/foundations/probability/mixtures-latent.mdx, src/widgets/prob/mixture/, content/formulas/prob/responsibility.yaml, code/snippets/prob/mixture.py, src/lib/math/gauss2.ts
- **Проверка:** validate, lint, build, check, vitest 586 (gauss2 ×8), pytest, check_consistency, e2e III.12 и раскладка iii12 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.13 — энтропия, кросс-энтропия, KL.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.11 L-III.11 — многомерное нормальное распределение — готов
- **Сделано:** урок multivariate-normal (три цикла: плотность по множителям, эллипсы уровня, выборка и условные), виджет «Редактор μ и Σ», игра «Скульптор Σ» (/games/sigma-sculptor/, KL между облаком и догадкой), модель src/lib/math/gauss2.ts, формула f.gaussian-axes, генераторы prob.mahalanobis и prob.gauss-axes, сниппет mvn.py с тестом
- **Файлы:** content/courses/foundations/probability/multivariate-normal.mdx, src/widgets/prob/gauss-editor/, src/games/sigma-sculptor/, src/lib/math/gauss2.ts, content/formulas/prob/gaussian-axes.yaml, code/snippets/prob/mvn.py
- **Проверка:** validate, lint, build, check, vitest 581, pytest, check_consistency, e2e III.11 и игры, раскладка iii11 и sigmagame (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.12 — смеси и скрытые переменные.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.10 L-III.10 — случайные векторы и линейные преобразования — готов
- **Сделано:** урок random-vectors (три цикла: среднее и Σ ⪰ 0, Cov(AX + b) = AΣAᵀ, плотность и |det A|), виджет «Линейное преобразование облака», формула f.covariance-linear, генераторы prob.cov-linear (матрица и aᵀΣa) и prob.density-linear, сниппет random_vectors.py с тестом; e2e: axe ждёт конца переходов (reducedMotion) — гонка на кнопке «Следующий уровень» в CI PR #27
- **Файлы:** content/courses/foundations/probability/random-vectors.mdx, src/widgets/prob/cloud-transform/, content/formulas/prob/covariance-linear.yaml, code/snippets/prob/random_vectors.py, tests/e2e/support.ts
- **Проверка:** validate, lint, build, check, vitest 573, pytest, check_consistency, e2e III.10 и раскладка iii10 (axe), игры min-max-saddle и dist-zoo ×3
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.11 — многомерное нормальное распределение.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.9 L-III.9 — совместные распределения и ковариация — готов
- **Сделано:** урок joint-distributions (три цикла: совместное/маргинальное/условное, ковариация и корреляция, условное матожидание), виджет «Облако точек», игра «Угадай корреляцию» (/games/guess-correlation/), модель src/lib/math/correlation.ts, формула f.total-expectation, генераторы prob.joint-marginal и prob.covariance, сниппет covariance.py с тестом
- **Файлы:** content/courses/foundations/probability/joint-distributions.mdx, src/widgets/prob/scatter-cloud/, src/games/guess-correlation/, src/lib/math/correlation.ts, content/formulas/prob/total-expectation.yaml, code/snippets/prob/covariance.py
- **Проверка:** validate, lint, build, check, vitest 568, pytest, check_consistency, e2e III.9 и игры, раскладка iii9 и corrgame (axe)
- **Отклонения от плана и решения:** «перетаскивание» точки в виджете сделано бегунками x₀, y₀ выброса: доступно с клавиатуры, в наборе виджетов нет перетаскивания точек
- **Следующий шаг:** L-III.10 — случайные векторы и линейные преобразования.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.8 L-III.8 — предельные теоремы и метод Монте-Карло — готов
- **Сделано:** урок limit-theorems (четыре цикла: ЗБЧ, Монте-Карло, ЦПТ, оценка объединения и ★ Хёффдинг), виджеты «Бегущее среднее» и «Гистограмма суммы», лабораторная prob/clt_simulations, формула f.sample-mean-variance, генераторы prob.mc-error и prob.union-bound, сниппет limits.py с тестом
- **Файлы:** content/courses/foundations/probability/limit-theorems.mdx, src/widgets/prob/limit-theorems/, notebooks/src/prob/clt_simulations.py, content/formulas/prob/sample-mean-variance.yaml, code/snippets/prob/limits.py
- **Проверка:** validate, lint, build, check, vitest 558, pytest, nbmake, check_consistency, e2e III.8 и раскладка iii8 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.9 — совместные распределения и ковариация.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.7 L-III.7: непрерывные распределения — готов
- **Сделано:** урок continuous-distributions (четыре цикла: равномерное и показательное, нормальное и стандартизация, Лапласа и логистическое, бета и ★ Дирихле), виджет «Обозреватель непрерывных распределений», модель src/lib/math/continuous.ts (erf, lgamma), формула f.standardization, генераторы prob.normal-rule и prob.cont-moments, сниппет prob/continuous.py с тестом
- **Файлы:** content/courses/foundations/probability/continuous-distributions.mdx, src/widgets/prob/cont-explorer/, src/lib/math/continuous.ts, content/formulas/prob/standardization.yaml, code/snippets/prob/continuous.py
- **Проверка:** validate, lint, build, check, vitest 551, pytest, check_consistency, e2e урока и layout iii7 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.8 — предельные теоремы и метод Монте-Карло.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.6 L-III.6: дискретные распределения и игра «Зоопарк распределений» — готов
- **Сделано:** урок discrete-distributions (три цикла: Бернулли, биномиальное, геометрическое; Пуассон; категориальное и мультиномиальное), виджет «Обозреватель распределений», игра «Зоопарк распределений» (5 уровней), общая модель src/lib/math/distributions.ts, формула f.binomial-mean, генераторы prob.family-moments и prob.point-prob, сниппет prob/discrete.py с тестом
- **Файлы:** content/courses/foundations/probability/discrete-distributions.mdx, src/widgets/prob/dist-explorer/, src/games/dist-zoo/, src/lib/math/distributions.ts, content/formulas/prob/binomial-mean.yaml, code/snippets/prob/discrete.py
- **Проверка:** validate, lint, build, check, vitest, pytest, check_consistency, e2e урока, игры и layout iii6/zoogame (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.7 — непрерывные распределения.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.5 L-III.5: матожидание, дисперсия, неравенство Йенсена — готов
- **Сделано:** урок expectation-variance (три цикла: центр масс и LOTUS, дисперсия и Var(aX + b), Йенсен и EM), виджет «Матожидание как центр масс» (fast-check: Var-тождество, Йенсен), формула f.variance-identity, генераторы prob.ev-var, prob.var-linear, prob.jensen, сниппет prob/moments.py с тестом, понятие prob.expectation
- **Файлы:** content/courses/foundations/probability/expectation-variance.mdx, src/widgets/prob/center-mass/, content/formulas/prob/variance-identity.yaml, src/lib/exercises/generators/prob.ts, code/snippets/prob/moments.py
- **Проверка:** validate, lint, build, check, vitest 529, pytest, check_consistency, e2e урока и layout iii5 (axe)
- **Отклонения от плана и решения:** выпуклость уже введена в II.5 — урок ссылается на неё, а не вводит заново
- **Следующий шаг:** L-III.6 — дискретные распределения.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.4 L-III.4: случайные величины — PMF, PDF, CDF — готов
- **Сделано:** урок random-variables (четыре цикла: PMF и индикатор, плотность и CDF, плотность g(X), i.i.d.), виджет «Плотность и CDF при перетаскивании порога», формула f.density-transform, генераторы prob.pmf-cdf, prob.interval-prob, prob.linear-density, сниппет prob/density.py с тестом, понятие prob.random-variable
- **Файлы:** content/courses/foundations/probability/random-variables.mdx, src/widgets/prob/density-cdf/, content/formulas/prob/density-transform.yaml, src/lib/exercises/generators/prob.ts, code/snippets/prob/density.py
- **Проверка:** validate, lint, build, check, vitest 525, pytest, check_consistency, e2e урока и layout iii4 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.5 — матожидание, дисперсия, неравенство Йенсена.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.3 L-III.3: проверка урока «Байес» по определению готовности — готов
- **Сделано:** урок bayes (S2.08) сверен с определением готовности: цели карточки (полная вероятность, Байес, базовая частота, последовательное обновление) проверяются заданиями, формулы в реестре, термины в глоссарии, PyCode и игра «Байес-детектив»; время урока приведено к карточке (120 минут)
- **Файлы:** content/courses/foundations/probability/bayes.mdx
- **Проверка:** validate, e2e lesson-iii3
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.4 — случайные величины: PMF, PDF, CDF.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.2 L-III.2: условная вероятность и независимость — готов
- **Сделано:** урок conditional-independence (три цикла: условие сужает мир, формула умножения, независимость и условная независимость), режим «A | B» и проверка независимости в виджете «События как области», формула f.chain-rule-probability, генераторы prob.cond-dice и prob.independence-check, сниппет prob/conditional.py (две монеты) с тестом
- **Файлы:** content/courses/foundations/probability/conditional-independence.mdx, src/widgets/prob/events/, content/formulas/prob/chain-rule-probability.yaml, src/lib/exercises/generators/prob.ts, code/snippets/prob/conditional.py
- **Проверка:** validate, lint, build, check, vitest 516, pytest, check_consistency, e2e урока и layout iii2 (axe)
- **Отклонения от плана и решения:** виджет III.1 расширен, а не новый: практика карточки «условие сужает мир» — режим A | B на той же сетке
- **Следующий шаг:** L-III.3 — проверить урок «Байес» по определению готовности.
- **Вопросы пользователю:** —

### 2026-10-26 — L-III.1 L-III.1: вероятностное пространство — готов
- **Сделано:** урок probability-space (три цикла: исходы и события, аксиомы и включения-исключения, ★ подсчёт и число мономов), виджет «События как области», формула f.inclusion-exclusion, генераторы prob.dice-event и prob.monomials, сниппет prob/events.py с тестом
- **Файлы:** content/courses/foundations/probability/probability-space.mdx, src/widgets/prob/events/, content/formulas/prob/inclusion-exclusion.yaml, src/lib/exercises/generators/prob.ts, code/snippets/prob/events.py
- **Проверка:** validate, lint, build, vitest, pytest, e2e урока и layout iii1 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-III.2 — условная вероятность и независимость.
- **Вопросы пользователю:** —

### 2026-10-25 — S4.L2 уроки модуля II и итоговая проверка — готова
- **Сделано:** итоговая проверка модуля II: ExerciseSet из девяти задач (II.1–II.8, II.10) в конце урока II.10, e2e проверяет 9 из 9
- **Файлы:** content/courses/foundations/calculus/multiple-integrals.mdx, tests/e2e/lesson-calc.spec.ts
- **Проверка:** validate, build, e2e модуля II
- **Следующий шаг:** S4.L3.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.10 L-II.10: кратные интегралы и замена переменных — готов
- **Сделано:** урок multiple-integrals (три цикла: Фубини, замена переменных и полярные координаты, гауссов интеграл), виджет «Как растягивается площадь», формула f.gaussian-integral (шаги проверены квадратурой), генераторы calc.double-integral, calc.area-scale, calc.polar-integral, сниппет integrals.py с тестом
- **Файлы:** content/courses/foundations/calculus/multiple-integrals.mdx, src/widgets/calc/area-stretch/, content/formulas/calc/gaussian-integral.yaml, src/lib/exercises/generators/calc.ts, code/snippets/calculus/integrals.py
- **Проверка:** validate, lint, build, check, vitest, pytest, check_consistency, e2e урока и layout ii10 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** итоговая проверка модуля II.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.9 L-II.9 ★: двойственность и условия KKT — готов
- **Сделано:** урок duality-kkt (два цикла: KKT и дополняющая нежёсткость, двойственная задача и SVM), виджет «Активное и неактивное ограничение», формула f.dual-projection, генератор calc.kkt-alpha, понятие calc.kkt (core: false)
- **Файлы:** content/courses/foundations/calculus/duality-kkt.mdx, src/widgets/calc/kkt/, content/formulas/calc/dual-projection.yaml, src/lib/exercises/generators/calc.ts
- **Проверка:** validate, lint, build, check, vitest 502, pytest, check_consistency, e2e урока и layout ii9 (axe)
- **Отклонения от плана и решения:** урок-углубление без ячейки Python: численная проверка двойственности — в model.test.ts виджета (fast-check)
- **Следующий шаг:** L-II.10 — кратные интегралы.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.8 L-II.8: множители Лагранжа; починка «Подгони прямую» — готов
- **Сделано:** урок lagrange (три цикла: касание и лагранжиан, PCA — собственный вектор и λ, MLE категориального распределения), виджет «Касание линии уровня и ограничения», формула f.categorical-mle, генераторы calc.lagrange-line, calc.lagrange-eig, calc.categorical-mle, сниппет lagrange.py с тестом; в «Подгони прямую» уровень «выброс» иногда имел оптимум за бегунком — генератор перетягивает выборку
- **Файлы:** content/courses/foundations/calculus/lagrange.mdx, src/widgets/calc/lagrange/, content/formulas/calc/categorical-mle.yaml, src/lib/exercises/generators/calc.ts, code/snippets/calculus/lagrange.py, src/games/fit-line/model.ts
- **Проверка:** validate, lint, build, check, vitest 497, pytest, check_consistency, e2e урока и layout ii8 (axe), e2e «Подгони прямую»
- **Отклонения от плана и решения:** найдена и исправлена ошибка в игре S2.07: property-тест падал на 8 seed из 10 000
- **Следующий шаг:** L-II.9 — двойственность и KKT (★).
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.7 L-II.7: метод Ньютона — готов
- **Сделано:** урок newton (три цикла: касательная к f′, многомерный шаг и XᵀDX, сравнение с GD и контроль шага), виджет «Касательные Ньютона», формула f.newton-step, генераторы calc.newton-1d и calc.newton-logistic, сниппет newton.py с тестом (6 шагов Ньютона против 403 шагов спуска)
- **Файлы:** content/courses/foundations/calculus/newton.mdx, src/widgets/calc/newton/, content/formulas/calc/newton-step.yaml, src/lib/exercises/generators/calc.ts, code/snippets/calculus/newton.py
- **Проверка:** validate, lint, build, check, vitest 491, pytest, check_consistency, e2e урока и layout ii7 (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-II.8 — множители Лагранжа.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.6 L-II.6: градиентный спуск и SGD, игры и лабораторная — готов
- **Сделано:** урок gradient-descent (четыре цикла: спуск и подъём, порог 2/λ_max и обусловленность, SGD и мини-батч, покоординатный спуск), игры «Порог расходимости» и «Спуск в тумане», лабораторная calc/apartments_gd (капстоун модуля II), формула f.gd-quadratic, генераторы calc.gd-step и calc.lr-threshold, сниппет gd.py с тестами
- **Файлы:** content/courses/foundations/calculus/gradient-descent.mdx, src/games/divergence/, src/games/foggy-descent/, notebooks/src/calc/apartments_gd.py, content/formulas/calc/gd-quadratic.yaml, code/snippets/calculus/gd.py
- **Проверка:** validate, lint, build, check, vitest 481, pytest, nbmake 4 ноутбука, check_consistency, e2e урока, обеих игр и layout (axe)
- **Отклонения от плана и решения:** в «Спуске в тумане» добавлен короткий шаг 0.2: с одним шагом 0.5 спуск по стрелке на вытянутой чаше зацикливался
- **Следующий шаг:** L-II.7 — метод Ньютона.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.5 L-II.5: выпуклость — готов
- **Сделано:** урок convexity (четыре цикла: хорда, критерии, локальный минимум глобален с планом доказательства, операции и логистическая потеря), виджет «Хорда над графиком», формула f.logistic-loss-hessian, вид проверки hessian в харнессе (с тестом на сломанный гессиан), генераторы calc.convex-form и calc.convex-ops, сниппет convexity.py с тестом
- **Файлы:** content/courses/foundations/calculus/convexity.mdx, src/widgets/calc/chord/, content/formulas/calc/logistic-loss-hessian.yaml, code/mlf/formulas.py, src/lib/exercises/generators/calc.ts, code/snippets/calculus/convexity.py
- **Проверка:** validate, lint, build, check, vitest 471, pytest, check_consistency, e2e урока и layout ii5 (axe)
- **Отклонения от плана и решения:** в харнесс добавлен вид шага hessian (якобиан градиента), схема и типы обновлены
- **Следующий шаг:** L-II.6 — градиентный спуск.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.4 L-II.4: гессиан, ряд Тейлора, критические точки — готов
- **Сделано:** урок hessian-taylor (три цикла, предсказание, ошибка «∇f = 0 — минимум»), формула f.taylor-second-order, игра «Минимум, максимум или седло» (5 уровней), генераторы calc.hessian и calc.classify, сниппет hessian.py с тестом, понятие calc.hessian
- **Файлы:** content/courses/foundations/calculus/hessian-taylor.mdx, content/formulas/calc/taylor-second-order.yaml, src/games/min-max-saddle/, src/lib/exercises/generators/calc.ts, code/snippets/calculus/hessian.py
- **Проверка:** validate, lint, build, check, vitest 455, pytest, check_consistency, e2e урока, игры и layout ii4/saddlegame (axe)
- **Отклонения от плана и решения:** нет
- **Следующий шаг:** L-II.5 — выпуклость.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.3 Матричное дифференцирование — готов
- **Сделано:** Урок II.3: четыре цикла (градиент по вектору — ∇bᵀx, ∇xᵀAx = (A + Aᵀ)x; проверка размерностями и конечными разностями, ссылка на «Тетрис размерностей», ячейка Python; градиент по матрице — ∇tr(AB) = Bᵀ, ∇log|det A| = A⁻ᵀ, GDA; нормальные уравнения через градиент — формула f.normal-equations, вывод по шагам, «найди ошибку»). Правило rule.grad-trace; генератор calc.matrix-grad; ячейка calculus/matrix_grad.py закреплена тестом.
- **Файлы:** content/courses/foundations/calculus/matrix-calculus.mdx, content/formulas/rules/grad-trace.yaml, src/lib/exercises/generators/calc.ts, code/snippets/calculus/matrix_grad.py
- **Проверка:** vitest, pytest, validate, lint, check, check_consistency — чисто; e2e урока и layout ii3 — 14 passed; формулы на 390 px — чисто
- **Отклонения от плана и решения:** Игра «Тетрис размерностей» уже есть (I.3) — в II.3 на неё ссылка, отдельного режима не делал.
- **Следующий шаг:** L-II.4 — гессиан, ряд Тейлора, критические точки.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.2 Многомерное правило цепочки и якобиан — готов
- **Сделано:** Урок II.2: три цикла (якобиан и дифференциал; правило цепочки J_{g∘f} = J_g J_f и формула f.chain-rule-jacobian ∇(g∘f) = J_fᵀ∇g; вычислительный граф, прямой и обратный проход, обратное распространение ошибки). Виджет «Вычислительный граф» (calc/comp-graph) для L = (θᵀx − y)²; генераторы calc.jacobian, calc.jacobian-order, calc.backprop с численной сверкой; ячейка calculus/chain.py закреплена тестом; термины глоссария.
- **Файлы:** content/courses/foundations/calculus/chain-rule-jacobian.mdx, src/widgets/calc/comp-graph/*, content/formulas/calc/chain-rule-jacobian.yaml, src/lib/exercises/generators/calc.ts, code/snippets/calculus/chain.py
- **Проверка:** vitest, pytest, validate, lint, check, check_consistency — чисто; e2e уроков II.1–II.2 и layout — 16 passed; формулы на 390 px — чисто
- **Следующий шаг:** L-II.3 — матричное дифференцирование.
- **Вопросы пользователю:** —

### 2026-10-25 — L-II.1 Частные производные и градиент — готов
- **Сделано:** Урок II.1: четыре цикла (частные производные; градиент-столбец, линейное приближение, градиент потерь МНК и правило LMS, ячейка на «Квартирах»; производная по направлению — формула f.directional-derivative, Коши — Буняковский, перпендикулярность линиям уровня; критические точки, седло, нормальные уравнения). Виджет «Поле градиентов над линиями уровня» (calc/gradient-field); математика коник вынесена в lib/math/conics.ts. Генераторы calc.partial, calc.gradient-point, calc.directional, calc.critical-point с численной сверкой; ячейка calculus/gradient.py закреплена тестом; термины глоссария.
- **Файлы:** content/courses/foundations/calculus/gradient.mdx, src/widgets/calc/gradient-field/*, src/lib/math/conics.ts, src/lib/exercises/generators/calc.ts, content/formulas/calc/directional-derivative.yaml, code/snippets/calculus/gradient.py, tests/e2e/lesson-calc.spec.ts
- **Проверка:** vitest, pytest, validate, lint, check, check_consistency — чисто; e2e урока и layout ii1 — 8 passed; формулы на 390 px — чисто
- **Следующий шаг:** L-II.2 — многомерное правило цепочки и якобиан.
- **Вопросы пользователю:** —

### 2026-10-25 — S4.01 Отчёт о калибровке уверенности — готова
- **Сделано:** Логика src/lib/progress/calibration.ts (первые попытки с отметкой, повтор задачи один раз; уровни «угадываю / скорее да / уверен» с ожидаемыми 40 / 70 / 95 %; уроки, где «уверен» верен реже 70 % при двух и более ответах) с тестами; страница /progress/ (src/pages/progress.astro, src/client/calibration.ts): таблица, SVG-график, вывод, список уроков; отметка уверенности по умолчанию у final-упражнений и в ExerciseSet; id final-check у итоговой проверки; ссылка из ProgressFile.
- **Файлы:** src/lib/progress/calibration.ts, src/client/calibration.ts, src/pages/progress.astro, src/components/pedagogy/Exercise.astro, src/components/pedagogy/ExerciseSet.astro, src/components/layout/ProgressFile.astro, src/styles/layout.css, tests/e2e/progress.spec.ts
- **Проверка:** vitest 438; e2e progress и layout progress — 10 passed; полный e2e — 518 passed (2 падения — устаревшее ожидание текста в новом тесте, исправлено); lint, check — чисто
- **Отклонения от плана и решения:** Отдельной страницы прогресса не было — создана /progress/. Уровни уверенности качественные, поэтому ожидаемые доли (40 / 70 / 95 %) заданы в LEVELS и показаны в таблице.
- **Следующий шаг:** S4.L2.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.12 Капстоун: МНК как проекция; итоговая проверка модуля I — готов
- **Сделано:** Капстоун I.12 на «Квартирах» из урока 0.1: четыре цикла (пространство столбцов и нормальные уравнения, θ̂ = (0.852, 0.129) и цена 75 м²; геометрия остатка — центр масс, P² = P, tr P = d, Пифагор; зависимые признаки — площадь в футах, ранг 2, решение наименьшей нормы; чего не хватает — градиент, гребневая регрессия, обусловленность). Лабораторная «МНК как проекция» (notebooks/src/la/least_squares_projection.py, шесть заданий). Генератор la.normal-eq; ячейки la/least_squares.py закреплены тестом, копия генератора «Квартир» сверена с mlf.datasets. Итоговая проверка модуля I — ExerciseSet из двенадцати задач по урокам I.1–I.12. Модуль I и этап 3 закончены.
- **Файлы:** content/courses/foundations/linear-algebra/capstone-least-squares.mdx, notebooks/src/la/least_squares_projection.py, notebooks/la/least_squares_projection.ipynb, code/snippets/la/least_squares.py, code/tests/test_least_squares.py, src/lib/exercises/generators/la.ts
- **Проверка:** vitest 434; pytest; лабораторные nbmake — 3 passed; e2e капстоуна и layout i12 — 8 passed (все 12 задач модуля решаются, axe чисто); lint, check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** Капстоун без нового виджета: картинка урока — ячейки Python и лабораторная, как в карточке. Проверка Cloudflare «Workers Builds» красная на PR с #17 и падает мгновенно, не начав сборку; репозиторий не менялся, логи — только в панели Cloudflare (S1.13 [u]); комментарий в PR #20.
- **Следующий шаг:** S4.01 — отчёт о калибровке уверенности.
- **Вопросы пользователю:** Проверка «Workers Builds: machine-course» в Cloudflare падает на каждом коммите, не начав сборку. Посмотрите, пожалуйста, причину в панели Cloudflare: Workers → machine-course → Builds.

### 2026-10-16 — L-I.11 Сингулярное разложение и псевдообратная — готов
- **Сделано:** Урок I.11: четыре цикла (геометрия A = USVᵀ — окружность в эллипс, Avᵢ = σᵢuᵢ, отражения в U и V; σᵢ через AᵀA, формула f.svd-gram, ранг; малоранговое приближение, теорема Эккарта — Янга, главные компоненты; псевдообратная и решение наименьшей нормы, переобученная регрессия). Виджеты «Окружность → эллипс по шагам» (svd-steps) и «Сжать картинку SVD» (low-rank, Якоби в браузере). Понятия la.svd, la.pseudoinverse; правила rule.pinv-svd, rule.eckart-young; генераторы la.singular-values, la.min-norm, la.lowrank-error; ячейка la/svd.py закреплена тестом; термины глоссария.
- **Файлы:** content/courses/foundations/linear-algebra/svd-pseudoinverse.mdx, src/widgets/la/{svd-steps,low-rank}/*, content/formulas/la/svd-gram.yaml, content/formulas/rules/{pinv-svd,eckart-young}.yaml, content/concepts/la.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/svd.py
- **Проверка:** vitest 432; pytest; e2e уроков модуля I и layout — 260 passed, после перевода картинок на canvas тесты I.11 — 8 passed; lint (код выхода), check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** SVD 2 × 2 в виджете: σ₂ = |det A| / σ₁, а u₂ — поворот u₁ со знаком det A, без деления на малое σ₂ (fast-check нашёл почти вырожденную матрицу, у которой u₂ = Av₂/σ₂ выходил неединичным; добавлен регрессионный тест). Картинки — canvas в цветах токенов --ink и --paper: 4 600 прямоугольников SVG не давали axe уложиться в 30 с; таймаут axe-тестов раскладки поднят до 60 с — длинные уроки модуля I идут 20–30 с. Исправлена модель линий уровня I.10: меньшее по модулю λ считается через определитель — CI на main после PR #19 упал на контрпримере fast-check с λ ≈ 10⁻⁹ (регрессионный тест добавлен).
- **Следующий шаг:** L-I.12 — капстоун: МНК как проекция.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.10 Квадратичные формы и знакоопределённость — готов
- **Сделано:** Урок I.10: пять циклов (квадратичная форма и запись через элементы; знакоопределённость, формула f.quadratic-eigen и критерий по собственным значениям, ловушка с несимметричной матрицей; линии уровня — эллипсы, полосы, гиперболы, гауссиана; отношение Рэлея и главные компоненты; матрица Грама, корень из матрицы, ★ Холецкий). Виджет «Линии уровня xᵀAx» (src/widgets/la/level-sets, кривые в собственных осях проверены fast-check) и элемент набора Polyline. Правила rule.gram-psd, rule.sqrt-psd; генераторы la.psd-check, la.rayleigh; ячейка la/quadratic.py закреплена тестом; термины глоссария.
- **Файлы:** content/courses/foundations/linear-algebra/quadratic-forms.mdx, src/widgets/la/level-sets/*, src/widgets/_kit/Polyline.tsx, content/formulas/la/quadratic-eigen.yaml, content/formulas/rules/{gram-psd,sqrt-psd}.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/quadratic.py
- **Проверка:** vitest 419; pytest; e2e уроков модуля I и layout — 255 passed; lint (код выхода), check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** Цвета виджета: линии уровня — цвет данных (это множества точек x), отрицательные уровни отличаются пунктиром, собственные оси — карандашом. Тесту «все тексты задач разбираются KaTeX» поднят таймаут до 30 с: под нагрузкой e2e он перестал укладываться в 5 с.
- **Следующий шаг:** L-I.11 — сингулярное разложение и псевдообратная.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.9 Собственные значения и векторы — готов
- **Сделано:** Урок I.9: четыре цикла (собственные векторы — Av = λv, λ < 0 и λ = 0, с точностью до множителя; характеристическое уравнение, след и определитель, поворот без вещественных λ; диагонализация A = VΛV⁻¹ и степени, недиагонализуемый сдвиг; спектральная теорема A = QΛQᵀ и главные компоненты). Игра «Охота на собственные векторы» (/games/eigen-hunt, шесть уровней от диагональной матрицы до поворота: поймать Av ∥ v и выбрать λ). Правила rule.char-poly-2x2, rule.diagonal-power, rule.spectral; генераторы la.eigvals2, la.eigvec-check, la.eigen-power; ячейка la/eigen.py закреплена тестом.
- **Файлы:** content/courses/foundations/linear-algebra/eigen.mdx, src/games/eigen-hunt/*, src/pages/games/eigen-hunt.astro, content/formulas/rules/{char-poly-2x2,diagonal-power,spectral}.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/eigen.py
- **Проверка:** vitest 411; pytest; e2e уроков модуля I, layout и игры — 251 passed; lint (код выхода), check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** Поимка засчитывается по направлению (v в пределах 1.5° от собственного), а не по углу между v и Av: при целых градусах угол между прямыми у вытянутых матриц не падает ниже 2°. Поле игры подстраивается под норму A, чтобы образ единичной окружности помещался.
- **Следующий шаг:** L-I.10 — квадратичные формы и знакоопределённость.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.8 Ортогональность и проекции — готов
- **Сделано:** Урок I.8: четыре цикла (ортонормированный базис и ортогональные матрицы; проекция на пространство столбцов — формула f.residual-orthogonality из V.1, матрица P = X(XᵀX)⁻¹Xᵀ, МНК как проекция; расстояние до гиперплоскости и отступ SVM; ★ Грам — Шмидт и QR). Виджет «Проекция y на плоскость столбцов» (src/widgets/la/plane-projection): трёхмерная сцена ортографической камерой на Plane bare. Формула f.hyperplane-distance с выводом, правило rule.projection-idempotent; генераторы la.orthogonal-matrix, la.hyperplane-distance, la.project-orthogonal; ячейка la/projections.py закреплена тестом (ŷ совпадает с рисунком). Кит: опция Plane bare.
- **Файлы:** content/courses/foundations/linear-algebra/orthogonality-projections.mdx, src/widgets/la/plane-projection/*, src/widgets/_kit/Plane.tsx, content/formulas/la/hyperplane-distance.yaml, content/formulas/rules/projection-idempotent.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/projections.py
- **Проверка:** vitest 402; pytest; e2e полный — 456 passed, 170 skipped; lint (код выхода), check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** Трёхмерный виджет сделан без 3D-библиотеки: ортографическая проекция в китовом SVG, камера — бегунок φ. Между уроками исправлен баг игры «Переводчик сумм» (PR #16): числа уровня изредка уравнивали неверную цепочку с ответом — CI на main ловил это случайным seed fast-check.
- **Следующий шаг:** L-I.9 — собственные значения и векторы.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.7 Обратная матрица и определитель — готов
- **Сделано:** Урок I.7: три цикла (обратная матрица — определение, связь с рангом и системами, формула 2 × 2, (AB)⁻¹ = B⁻¹A⁻¹; определитель как площадь со знаком — рисунок «деформация сетки» из I.4, ориентация, det = 0; свойства и ML — det(AB), det(A⁻¹), det(cA), плотность гауссианы и ICA, solve вместо inv). Понятие la.determinant; правила rule.inverse-product, rule.det-product, rule.inverse-2x2; генераторы la.inverse2 (det = ±1, целый ответ), la.det-area, la.det-rules; ячейка la/inverse.py закреплена тестом. Радиокнопки «деформации сетки» на сенсорных экранах — 24 px (axe target-size после гидратации); тесты уроков модуля I получили лимит 90 с.
- **Файлы:** content/courses/foundations/linear-algebra/inverse-determinant.mdx, content/formulas/rules/{inverse-product,det-product,inverse-2x2}.yaml, content/concepts/la.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/inverse.py, src/styles/kit.css
- **Проверка:** vitest 395; pytest; e2e полный — 446 passed, 166 skipped; lint (код выхода), check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** Новый виджет не нужен: «деформация сетки» уже показывает параллелограмм и det A со знаком, композиция — det(AB). Предсказание знака по картинке — предсказание с рисунком 1 и вопросы о площади образа.
- **Следующий шаг:** L-I.8 — ортогональность и проекции.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.6 Системы уравнений и ранг — готов
- **Сделано:** Урок I.6: три цикла (сколько решений — прямые на плоскости и ранги A, [A | b]; пространство столбцов и ранг, игра «Попади в точку» на уровнях 4–5; ядро, все решения — частное плюс ядро, теорема о ранге и дефекте, зависимые признаки в регрессии). Виджет «Ax = b: нет решений, одно, бесконечно много» (src/widgets/la/system-lines). Понятие la.null-space, правило rule.solution-structure, генераторы la.solutions-count, la.kernel-vector, la.rank-nullity (тесты сверяют их с рангом по Гауссу); ячейка la/systems.py закреплена тестом. Кит: rank прямым шрифтом в подписях.
- **Файлы:** content/courses/foundations/linear-algebra/systems-rank.mdx, src/widgets/la/system-lines/*, content/formulas/rules/solution-structure.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/systems.py
- **Проверка:** vitest 391; pytest; e2e уроков модуля I, layout и «Попади в точку» — 221 passed; lint (по коду выхода), check, validate, check_consistency — чисто; формулы на 390 px — чисто
- **Отклонения от плана и решения:** В I.5 в main ушла ошибка линтера prefer-const (вывод линтера обрезался до последней строки) — исправлена отдельным PR #13; теперь линтер проверяется по коду выхода. Игра «Попади в точку» используется как есть: уровни 4–5 и есть «недостижимая цель».
- **Следующий шаг:** L-I.7 — обратная матрица и определитель.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.5 Транспонирование, симметрия, след — готов
- **Сделано:** Урок I.5: три цикла (транспонирование и (AB)ᵀ = BᵀAᵀ, число равно своему транспонированию; симметричные матрицы, разложение на симметричную и кососимметричную части; след, tr(AB) = tr(BA), циклические перестановки, xᵀAx = tr(Axxᵀ)). Понятие la.trace; правила rule.trace-cyclic и rule.trace-quadratic; формула f.quadratic-symmetric-part с выводом; генераторы la.transpose-chain, la.sym-part, la.trace-swap; тренажёр — упражнение-формула (Xθ − y)ᵀ с формой под полем; «найди ошибку» — выбор строки вывода; ячейка la/trace.py закреплена тестом. Длинные выключные формулы в уроках модулей 0 и I разбиты на строки: на 390 px ни одна не выходит за колонку.
- **Файлы:** content/courses/foundations/linear-algebra/transpose-trace.mdx, content/formulas/la/quadratic-symmetric-part.yaml, content/formulas/rules/{trace-cyclic,trace-quadratic}.yaml, content/concepts/la.yaml, src/lib/exercises/generators/la.ts, code/snippets/la/trace.py, уроки 0.1, 0.5, 0.6, 0.7, I.1–I.3 (формулы)
- **Проверка:** vitest 389; pytest; e2e полный — 426 passed, 158 skipped; после последней правки — урок I.5 и layout; lint, check, validate, check_consistency — чисто; скрипт переполнения формул на 390 px — чисто по всем урокам
- **Отклонения от плана и решения:** Игры у I.5 нет (так в каталоге интерактивов). След MathLive сам не набирает, поэтому след проверяется выбором и числом, а упражнение-формула — на транспонирование. Итоговая проверка — la.sym-part.
- **Следующий шаг:** L-I.6 — системы уравнений и ранг.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.4 Матрица как линейное отображение — проверка по определению готовности — готов
- **Сделано:** Урок I.4 (сделан в S2.08) сверен с определением готовности. Добавлены единичная и диагональная матрицы из карточки (с английскими терминами и глоссарием), раздел CS229 «Deep learning» — два линейных слоя без нелинейности дают один; время урока 90 минут вместо 40.
- **Файлы:** content/courses/foundations/linear-algebra/matrix-as-map.mdx, content/glossary.yaml
- **Проверка:** validate, build; e2e lesson-i4 — 8 passed
- **Отклонения от плана и решения:** Остальные пункты определения готовности выполнены ещё в S2.08: три цикла с проверками, la.from-images и la.compose-order, правила rule.matvec-columns и rule.matmul-composition, итоговая проверка.
- **Следующий шаг:** L-I.5 — транспонирование, симметрия, след.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.3 Умножение матриц: четыре взгляда — готов
- **Сделано:** Урок I.3: четыре цикла (строка на столбец и правило форм; столбцы и строки, AB ≠ BA; сумма внешних произведений, XᵀX — сумма по объектам; блоки, адамарово произведение, * и @ в NumPy, векторизация). Виджет «Четыре взгляда на AB» (src/widgets/la/matmul-views, три рисунка с разными взглядами). Игра «Тетрис размерностей» (/games/dim-tetris, шесть уровней от Av до XᵀXθ, блоки клетками цвета роли, транспонирование). Правила rule.matmul-outer и rule.gram-sum, генераторы la.matmul-column (столбец или строка), la.outer, la.shape-product; ячейки la/matmul.py закреплены тестом. Код в обратных кавычках в текстах упражнений (renderInline); GameShell передаёт dispatch полю игры.
- **Файлы:** content/courses/foundations/linear-algebra/matrix-multiplication.mdx, src/widgets/la/matmul-views/*, src/games/dim-tetris/*, src/pages/games/dim-tetris.astro, content/formulas/rules/{matmul-outer,gram-sum}.yaml, src/lib/exercises/generators/la.ts, src/markdown/core/inline.ts, code/snippets/la/matmul.py
- **Проверка:** vitest 381; pytest; e2e полный — 416 passed, 154 skipped; после правок — уроки модуля I, I.4, карта и layout — чисто; lint, check, validate, check_consistency — чисто; скриншоты 1440 светлая и 390 тёмная
- **Отклонения от плана и решения:** Цель «четыре способа» проверяется всеми: la.matmul2 (элемент), la.matmul-column (столбец на нечётных вариантах, строка на чётных), la.outer и rule.matmul-outer. Итоговая проверка — la.matmul-column, вариант 31 (столбец).
- **Следующий шаг:** L-I.4 — проверить урок «Матрица как отображение» по определению готовности.
- **Вопросы пользователю:** —

### 2026-10-16 — L-I.2 Скалярное произведение и нормы — готов
- **Сделано:** Урок I.2: четыре цикла (скалярное произведение и длина; нормы ℓ1, ℓ2, ℓ∞ и Фробениуса; проекция на вектор; неравенство Коши — Буняковского и угол в ℝ^d). Виджеты «Единичные шары норм» (src/widgets/la/norm-balls) и «Проекция с подвижным углом» (src/widgets/la/projection). Формулы f.vector-projection (минимум квадрата расстояния по t) и f.cauchy-schwarz (через остаток проекции). Генераторы la.norms, la.projection, la.angle; две ячейки la/norms.py (нормы в NumPy, средний |cos| случайных векторов падает с размерностью), вывод закреплён тестом. Кит: опция Plane equal (одинаковый масштаб осей), имена функций в подписях прямым шрифтом.
- **Файлы:** content/courses/foundations/linear-algebra/dot-product-norms.mdx, content/formulas/la/{vector-projection,cauchy-schwarz}.yaml, src/widgets/la/{norm-balls,projection}/*, src/widgets/_kit/{layout,format}.ts, src/lib/exercises/generators/la.ts, code/snippets/la/norms.py
- **Проверка:** vitest 365; pytest; e2e полный — 394 passed, 146 skipped; lint, check, validate, check_consistency — чисто; скриншоты 1440 светлая и 390 тёмная
- **Отклонения от плана и решения:** Плоскости кита растягивали оси по-разному: круг выходил эллипсом. Добавлена опция equal, её получили шары норм, проекция, и «Оболочка» из I.1. Итоговая проверка — la.projection. Угол вводится после неравенства Коши — Буняковского, как требует карточка.
- **Следующий шаг:** L-I.3 — умножение матриц: четыре взгляда.
- **Вопросы пользователю:** —

### 2026-10-15 — L-I.1 Векторы, линейные комбинации, оболочка — готов
- **Сделано:** Урок I.1: четыре цикла (векторы; комбинации и оболочка; линейная независимость; базис, размерность, подпространство). Виджет «Оболочка двух векторов» (src/widgets/la/span: бегунки c₁, c₂, заготовки — не параллельны, параллельны, b = 0; оболочка — решётка целых комбинаций или прямая). Игра «Попади в точку» (/games/span-hit, шесть уровней, граничные — параллельные векторы и цель вне прямой, кнопка «Невозможно»). Генераторы la.in-span и la.independence, понятие la.basis, ячейка la/span.py (ранг зависимого и независимого наборов, вывод закреплён тестом).
- **Файлы:** content/courses/foundations/linear-algebra/vectors-span.mdx, src/widgets/la/span/*, src/games/span-hit/*, src/pages/games/span-hit.astro, src/lib/exercises/generators/la.ts, code/snippets/la/span.py
- **Проверка:** vitest 356; pytest; e2e layout, урок I.1 и игра — 183; lint, check, validate, check_consistency — чисто; скриншоты 1440/390
- **Отклонения от плана и решения:** Урок рассчитан на 2 часа вместе с игрой и виджетом; итоговая проверка — la.lincomb, как задача диагностики. Игра пойдёт и в урок I.6 (уровни с недостижимой целью уже есть).
- **Следующий шаг:** L-I.2 — скалярное произведение и нормы.
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.9 Обозначения курса и CS229; итоговая проверка модуля 0 — готов
- **Сделано:** Урок 0.9: два цикла (нотация CS229 — сводная таблица; переводчик — русские учебники и конфликты символов Σ, |Σ|, σ, λ, ℓ, J). Генератор basics.cs229-reading: пять фрагментов CS229 (h_θ, J, шаг спуска :=, ℓ(θ) с «;», |Σ|) в обе стороны, неверные прочтения — конфликты и путаницы. Понятие nota.cs229. Итоговая проверка модуля «Старт» — ExerciseSet из восьми задач уроков 0.1, 0.3–0.9 в конце урока 0.9. Блок S3.L0 закрыт: девять уроков, три игры, виджет, лабораторная.
- **Файлы:** content/courses/foundations/start/notation.mdx, src/lib/exercises/generators/basics.ts, content/concepts/nota.yaml, tests/e2e/lesson-start.spec.ts
- **Проверка:** vitest 347; pytest; e2e урок 0.9 и проверка модуля (8 из 8) — 2; полный e2e — в журнале PR; lint, check, validate, check_consistency — чисто
- **Отклонения от плана и решения:** Итоговая проверка модуля 0 стоит в конце урока 0.9: отдельного урока-капстоуна у модуля нет (у модуля I это I.12). Задачи набора — с другими seed, чем итоговые проверки уроков.
- **Следующий шаг:** L-I.1 — векторы, линейные комбинации, оболочка и игра «Попади в точку».
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.8 Минимум NumPy: массивы, формы, векторизация — готов
- **Сделано:** Урок 0.8: три цикла (массивы и формы; @, транспонирование, broadcasting, оси; векторизация) и лабораторная «NumPy за час» (notebooks/src/start/numpy_minimum.py: шесть заданий — формы, векторизация J, стандартизация, баг с (n, 1), счёт классов индикатором, время). Сниппет start/numpy_minimum.py (данные, цикл, векторно) общий для урока и лабораторной; вывод ячейки закреплён тестом. Понятие nota.arrays. mlf.check.regression_data — публичный генератор данных для matches, с весами θ. Блоки ```python в уроках подсвечиваются токенами курса (Shiki выключен), короткий код в строке не рвётся; валидатор запрещает код в лиде.
- **Файлы:** content/courses/foundations/start/numpy-minimum.mdx, notebooks/src/start/numpy_minimum.py, notebooks/start/numpy_minimum.ipynb, code/snippets/start/numpy_minimum.py, code/mlf/check.py, src/markdown/core/plugins.ts, astro.config.mjs
- **Проверка:** vitest 347; pytest; лабораторные pytest --nbmake — 2; e2e уроки модуля 0, layout, math — 180; lint, check, validate, check_consistency — чисто
- **Отклонения от плана и решения:** Первый блок ```python в уроке упал на axe: цвета Shiki не проходят контраст на фоне блока «Типичная ошибка». Подсветка переведена на собственные токены, как у ячеек. В лиде код в обратных кавычках не отображался, а « - » типограф делал тире — теперь это ошибка валидатора.
- **Следующий шаг:** L-0.9 — обозначения курса и CS229.
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.7 Интеграл — готов
- **Сделано:** Урок 0.7: три цикла (площадь как сумма; первообразная и замена переменной; несобственный интеграл). Виджет «Сумма прямоугольников → площадь» (src/widgets/calc/riemann: x², e⁻ˣ, e^(−x²/2); левые, средние, правые точки; n до 64), рисунки 1–2. Формула f.exponential-normalization с выводом, правило rule.gaussian-integral (без вывода, вывод — II.10), понятие calc.integral. Ячейка Монте-Карло start/monte_carlo.py, вывод закреплён в code/tests/test_monte_carlo.py.
- **Файлы:** content/courses/foundations/start/integral.mdx, src/widgets/calc/riemann/*, src/components/widgets/Riemann.astro, content/formulas/calc/exponential-normalization.yaml, content/formulas/rules/gaussian-integral.yaml, code/snippets/start/monte_carlo.py
- **Проверка:** vitest, pytest, e2e урока 0.7 — 2; lint, check, validate, check_consistency — чисто; скриншоты 1440/390
- **Отклонения от плана и решения:** Интегралы в проверках формул — суммы по средним точкам на широком отрезке (без np.trapezoid: его нет в NumPy 1.x). У правила гауссова интеграла символов нет — проверка работает и с пустым списком. Ошибка меньше 10⁻⁴ в виджете пишется словами, иначе показание «0.0000» выглядело бы точным ответом.
- **Следующий шаг:** L-0.8 — минимум NumPy и лабораторная «NumPy за час».
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.6 Производная и правило цепочки — готов
- **Сделано:** Урок 0.6: три цикла (производная; правило цепочки; численная проверка). Формула f.log-sigmoid-derivative (d/dz log g = 1 − g, четыре шага с проверкой градиента), понятия calc.derivative и calc.chain-rule, генератор basics.derivative (многочлен или произведение скобок в точке). Ячейка Python start/numdiff.py: прямая и центральная разности для x³ при h от 0.1 до 10⁻¹²; вывод закреплён в code/tests/test_numdiff.py.
- **Файлы:** content/courses/foundations/start/derivative-refresher.mdx, content/formulas/calc/log-sigmoid-derivative.yaml, code/snippets/start/numdiff.py, code/tests/test_numdiff.py, src/lib/exercises/generators/basics.ts
- **Проверка:** vitest, pytest, e2e урока 0.6 — 2; lint, check, validate, check_consistency — чисто; скриншоты 1440/390
- **Отклонения от плана и решения:** Функция в ячейке — x · x · x, а не x**3: только сложения и умножения, поэтому округления одинаковы в Pyodide и CPython и тест сверяет вывод до цифры.
- **Следующий шаг:** L-0.7 — интеграл.
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.5 Экспонента, логарифм, сигмоида — готов
- **Сделано:** Урок 0.5: три цикла (экспонента и логарифм; логарифм правдоподобия и underflow; сигмоида). Правила rule.log-product, rule.sigmoid-symmetry, rule.logsumexp-shift, формула f.sigmoid-derivative с выводом в четыре шага; понятие calc.sigmoid. Ячейка Python start/underflow.py (произведение 1100 вероятностей — 0.0, сумма логарифмов, log-sum-exp со сдвигом), числа закреплены в code/tests/test_underflow.py. Игра «Underflow» (/games/underflow): прогноз объекта, на котором произведение станет нулём, сумма логарифмов, сравнение двух моделей с нулевым правдоподобием. Валидатор: заголовок таблицы из одной формулы — ошибка (axe empty-table-header). Правило из реестра делится на части по «=» вне скобок.
- **Файлы:** content/courses/foundations/start/exp-log-sigmoid.mdx, content/formulas/rules/{log-product,sigmoid-symmetry,logsumexp-shift}.yaml, content/formulas/calc/sigmoid-derivative.yaml, code/snippets/start/underflow.py, src/games/underflow/*, src/lib/content/rule-instance.ts, src/lib/content/validate.ts
- **Проверка:** vitest 337; pytest 77; e2e урок 0.5, обе игры модуля, «Подгони прямую» — 21; lint, check, validate, check_consistency — чисто; скриншоты 1440/390
- **Отклонения от плана и решения:** Черновик игры попал ещё в коммит L-0.4 (commit.sh делает git add -A), доделан здесь. У «уверенной модели» вероятности от 0.4: произведение чисел больше 0.5 во float64 застревает на 2⁻¹⁰⁷⁴ и нулём не становится. График — «сколько нулей после запятой» (−log₁₀ ∏ pᵢ) с осью n внизу. Page Up у бегунка — десятая часть шкалы, а не десять шагов: справка в обеих играх исправлена. Пользователь попросил вливать готовые срезы в main: после L-0.4 открыт и влит PR #3.
- **Следующий шаг:** L-0.6 — производная и правило цепочки.
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.4 Суммы, произведения, индикатор — готов
- **Сделано:** Урок 0.4: четыре цикла (знак суммы и произведения; двойные суммы и матрицы; индикатор; геометрический ряд), ошибки «выносить зависящее от индекса» и (Σa)² ≠ Σa². Правило rule.bilinear-sum (xᵀAy как двойная сумма, мутации — перестановки индексов) и формула f.geometric-series с выводом по шагам; новый вид выборки fraction. Генераторы basics.sum-square, basics.bilinear, basics.geometric; понятие nota.indicator. Игра «Переводчик сумм» (/games/sum-translator): цепочка множителей с ⊤ переводится обратно в индексы, проверка на двух наборах чисел, 7 уровней до Xᵀy и XᵀX; формулы из HTML шрифтами KaTeX (токен --font-math-upright).
- **Файлы:** content/courses/foundations/start/sums-products-indicators.mdx, content/formulas/rules/bilinear-sum.yaml, content/formulas/calc/geometric-series.yaml, src/games/sum-translator/*, src/pages/games/sum-translator.astro, src/lib/exercises/generators/basics.ts, tests/e2e/sum-translator.spec.ts
- **Проверка:** vitest 331; pytest 71; e2e — 299 passed (полный прогон; одно падение подсказок игры на телефоне устранено ожиданием каждой подсказки), урок 0.4 и игра — 12; lint, check, validate, check_consistency — чисто; скриншоты 1440/390
- **Отклонения от плана и решения:** Индикатор — как в CS229, 1{·}: KaTeX рисует \mathbb{1} обычной единицей, и заметка «в курсе — 𝟙» показывала два одинаковых знака. Игра проверяет ответ на числах, а не по форме: xᵀy и yᵀx, xᵀAy и yᵀAᵀx принимаются обе; что принятая цепочка не бывает ложной, проверяет fast-check по всем цепочкам до трёх множителей.
- **Следующий шаг:** L-0.5 — экспонента, логарифм, сигмоида и игра «Underflow».
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.3 Язык математики: множества, отображения, кванторы — готов
- **Сделано:** Урок 0.3: три цикла (множества и ℝᵈ, ∈ и ⊂; отображения — функция, значение, образ, композиция; аргмин, кванторы, ∝) и практика «перевод туда и обратно» — генератор basics.read-notation (8 записей × 2 стороны, неверные варианты — типичные путаницы). Ошибки ∈↔⊂, min↔argmin, ∝↔=. Понятия nota.sets и nota.argmin, глоссарий. Итоговая проверка — basics.argmin. Типограф: однострочные компоненты MDX (<Note>…</Note>) типографятся как абзац — кавычка после формулы больше не разворачивается («…«), короткие формулы в заметках не рвутся.
- **Файлы:** content/courses/foundations/start/language-of-math.mdx, content/concepts/nota.yaml, content/glossary.yaml, src/lib/exercises/generators/basics.ts, src/markdown/core/plugins.ts, tests/e2e/lesson-start.spec.ts
- **Проверка:** vitest 315; e2e урок 0.3 и layout — 123; lint, check, validate, check_consistency — чисто; скриншоты 1440/390 без горизонтальной прокрутки
- **Отклонения от плана и решения:** Таблица значений f(x) — вертикальная: строчная таблица на телефоне складывалась в карточки без подписи «точка x». Формулу Байеса в тексте разбивать можно только по ∝ (группы в фигурных скобках).
- **Следующий шаг:** L-0.4 — суммы, произведения, индикатор и игра «Переводчик сумм».
- **Вопросы пользователю:** —

### 2026-10-15 — L-0.1 Регрессия руками за 15 минут — готов
- **Сделано:** Урок 0.1: два цикла (прямая на глаз — модель, ошибка, J; чего не хватает — карта модулей I–IV), рисунок «Подгонка прямой» без кнопки минимума, ошибка «сумма со знаком», генератор basics.sse (итоговая проверка). Набор «Квартиры» (code/mlf/datasets.py, экспорт и тест). Игра «Подгони прямую» (/games/fit-line): уровни «наклон», «наклон и сдвиг» (+3 млн), «выброс»; сдача — J не больше минимума на 5 %; решаемость на сетке бегунков — fast-check. Понятие ml.loss.
- **Файлы:** content/courses/foundations/start/regression-by-hand.mdx, code/mlf/datasets.py, src/games/fit-line/*, src/pages/games/fit-line.astro, src/lib/exercises/generators/basics.ts
- **Проверка:** vitest 314; pytest 66; e2e урок 0.1 и игра — 4; lint, check, validate, check_consistency — чисто; скриншоты 1440/390 без горизонтальной прокрутки
- **Отклонения от плана и решения:** Шаги бегунков игры — 0.1 и 0.002: при 0.25 и 0.005 на части выборок минимум не достигался в пределах 5 % (поймал fast-check). Уровень «наклон и сдвиг» — цены +3 млн («с ремонтом»), иначе прямая через ноль почти не хуже.
- **Следующий шаг:** L-0.3 — язык математики.
- **Вопросы пользователю:** —

### 2026-10-15 — S3.06 Размерности в реальном времени — готова
- **Сделано:** Анализ форм в Python — по AST кода ячейки в её же пространстве имён, только верхний уровень (в функциях имена значат другое) и без вызовов функций (побочные эффекты). Найдено: ast.Name без номеров строк не компилировался — fix_missing_locations; ошибки разбора Compute Engine приходят в обёртке {fn: …}.
- **Файлы:** src/lib/symbolic/shape.ts, src/client/formula-input.ts, src/python/{shapes,worker,runtime,protocol,cell}.ts, src/components/python/PyCell.astro, tests/e2e/{formula,python}.spec.ts
- **Проверка:** vitest 309; e2e 248 (90 пропущено); lint, check, validate — чисто
- **Следующий шаг:** S3.L0 — уроки модуля 0 (дальше L-0.1).
- **Вопросы пользователю:** —

### 2026-10-15 — S3.05 Диагноз ошибок по мутациям — готова
- **Сделано:** Мутация с ошибкой формы (XᵀΘᵀ) не вычисляется — сравнивается запись без скобок; иначе — значение на случайных матрицах. Подстановка символов в TeX — токенизатором: AB — два символа, буквы \\top — нет. Неверный градиент из теста S3.04 теперь называется прямо («знак»).
- **Файлы:** content/formulas/rules/*.yaml, code/mlf/formulas.py, code/tests/test_formulas.py, src/lib/content/rule-instance.ts, src/lib/symbolic/{check,derivation,equivalent}.ts, src/components/pedagogy/Exercise.astro, src/client/exercise.ts
- **Проверка:** pytest 63; vitest 306; e2e formula и v1 — 20; lint, validate, check_consistency — чисто
- **Следующий шаг:** S3.06 — размерности в реальном времени.
- **Вопросы пользователю:** —

### 2026-10-15 — S3.04 Проверка вывода ученика по шагам — готова
- **Сделано:** Парсер не знает \\nabla — вид строки определяется по тексту до разбора; «= 0» с матрицей слева — ноль-число как нулевая матрица; вырожденная обратная — ошибка формы (попытка засчитывается). Харнесс повторяет виды проверок code/mlf/formulas.py (same, gradient, stationary, solution) на тех же размерах.
- **Файлы:** src/lib/symbolic/derivation.ts, derivation.test.ts, src/client/exercise.ts, src/components/pedagogy/Exercise.astro, linear-regression.mdx, tests/e2e/formula.spec.ts
- **Проверка:** vitest 300; e2e formula, v1, layout — 117; lint, check, validate — чисто
- **Следующий шаг:** S3.05 — диагноз ошибок по мутациям.
- **Вопросы пользователю:** —

### 2026-10-15 — S3.03 Ввод формул и проверка символьных ответов — готова
- **Сделано:** Из Compute Engine взят только модуль latex-syntax (парсер в MathJSON, 415 КБ): вычислительное ядро (3.4 МБ) не нужно — значения считает свой вычислитель с матрицами (сложение, произведение, транспонирование, обратная, след, определитель, норма, log/exp/σ, x^{(i)}). Особенности парсера: \det A \det B = det(A det B); x^{(i)\top} читается как (i)·True — обработано. MathLive и парсер — отдельные чанки; npm audit — старые уязвимости braces в инструментах линтинга, не от новых пакетов.
- **Файлы:** src/lib/symbolic/{evaluate,equivalent,parse,check}.ts, src/client/formula-input.ts, src/client/exercise.ts, src/components/pedagogy/Exercise.astro, tests/e2e/formula.spec.ts
- **Проверка:** vitest 288; e2e formula, v1, hosting, pilot, know — 68; lint, check, validate, check_consistency — чисто
- **Следующий шаг:** S3.04 — проверка вывода ученика по шагам.
- **Вопросы пользователю:** —

### 2026-10-15 — S3.02 Карта курса, понятия, справка по опоре — готова
- **Сделано:** requires/cs229 перенесены из карточек в module.yaml скриптом и сверяются с карточками (V.2: «модули 0–IV» — пояснение, опора — V.1). Карта рисует рёбра клиентом по положению узлов; ниже 1100 px — списки. Путь «зачем это мне» — BFS вперёд по requires всех курсов до урока с cs229. Справка по опоре — первая опора без «знаю». axe поймал приглушение прозрачностью — заменено цветом.
- **Файлы:** content/courses/*/*/module.yaml, src/components/layout/CourseMap.astro, src/client/map.ts, src/lib/progress/graph.ts, src/pages/{map,concepts/index,concepts/[id]}.astro, src/components/pedagogy/PrereqHelp.astro, tests/e2e/map.spec.ts
- **Проверка:** vitest 280; e2e 236 (90 пропущено); pytest 61; lint, check, validate, check_consistency — чисто
- **Следующий шаг:** S3.03 — ввод формул и проверка символьных ответов.
- **Вопросы пользователю:** —

### 2026-10-15 — S3.01 Входная диагностика и урок 0.2 — готова
- **Сделано:** Диагностика по банку content/diagnostic.yaml в уроке 0.2 (написан целиком: L-0.2). Пропуск задач — только по прямым requires неверной задачи, без цепочки: иначе одна ошибка в 0.4 обрывала бы диагностику. Генераторы модуля 0 — basics.* (будущие итоговые проверки уроков 0.3–0.9). exercise:result теперь несёт attempt и hints. Проценты в генераторах вероятности — с неразрывным пробелом.
- **Файлы:** content/diagnostic.yaml, content/courses/foundations/start/how-the-course-works.mdx, src/components/pedagogy/Diagnostic.astro, src/client/diagnostic.ts, src/lib/diagnostic/plan.ts, src/lib/exercises/generators/basics.ts, tests/e2e/diagnostic.spec.ts
- **Проверка:** vitest 276; e2e: diagnostic, layout, know, hosting, pilot, iii3 — 131; lint, check, validate, check_consistency — чисто
- **Следующий шаг:** S3.02 — карта курса и навигация по графу.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.12 Итог этапа 2 — готова
- **Сделано:** Срез готов: уроки V.1, I.4, III.3 с выводами, виджетами, Python и итоговыми проверками; игры «Матрица-пазл» и «Байес-детектив»; лабораторная с Colab; режим пилота с опросом и отчётом; ревью S2.11 закрыто. Пользователю отправлены скриншоты, задан вопрос о pull request этапа 2.
- **Файлы:** docs/implementation/PLAN.md (S2.14)
- **Проверка:** все проверки S2.11 зелёные
- **Отклонения от плана и решения:** Пилот — ворота этапа 2 в обзоре плана; пользователь велел продолжать без остановок, поэтому пилот вынесен в отдельную задачу S2.14 [u], а этап 3 начат. Итоги пилота превратятся в задачи правок.
- **Следующий шаг:** S3.01 — диагностика (урок 0.2).
- **Вопросы пользователю:** Открыть pull request этапа 2 (docs/course-analysis → main)?

### 2026-10-15 — S2.11 Ревью среза: формулы, KaTeX в слое, переносы, виджеты — готова
- **Сделано:** Субагент снял 144 экрана и прогнал axe (0 нарушений). Критичное: формула полной вероятности обрезана, сырой LaTeX в карточке Байеса — исправлено; валидатор ловит математику вне $…$ в полях формул (29 мест исправлено). Найдено: katex.min.css был вне слоёв и перебивал все наши правила для формул (1.06em, отступы) — теперь слой katex. Важное: ввод матрицы, подписи GridMap, таблица V.1 (карточки на телефоне), переносы (src/markdown/core/nobr.ts), шапка, легенда символов, спойлер в III.3, матрицы в вариантах — исправлено.
- **Файлы:** src/markdown/core/{nobr,inline,plugins}.ts, src/styles/{global,math,layout,pedagogy,kit}.css, src/components/pedagogy/{Formula,Derivation,SymbolLegend}.astro, src/widgets/_kit/{Axis,Plane,Vector}.tsx, src/widgets/prob/bayes-grid/*, src/lib/content/validate.ts, content/formulas/**, bayes.mdx
- **Проверка:** vitest 267; e2e 202 (74 пропущено); pytest 61; nbmake 1; lint, check, validate, check_consistency — чисто
- **Отклонения от плана и решения:** «Матрица-пазл» на 390: рисунок и матрица помещаются в один экран после одной прокрутки к рисунку (637 px из 787) — не менял. Мелочи не исправлены: квадратные скобки в игре, курсивное det в виджетах, нативный бегунок детектива, «Q-» в конце строки каталога, ссылки-названия в каталоге.
- **Следующий шаг:** S2.12 — итог этапа 2.
- **Вопросы пользователю:** —

### 2026-10-15 — S3.07 S3.07 — проверка кода свойствами — готова
- **Сделано:** Сделана параллельно с ревью среза: зависит только от S2.09.
- **Файлы:** code/mlf/check.py, code/tests/test_check_properties.py, code/pyproject.toml, notebooks/src/la/normal_equations.py
- **Проверка:** pytest 61, сборка лабораторных + nbmake
- **Отклонения от плана и решения:** Нет.
- **Следующий шаг:** S2.11 — ревью среза (в работе: визуальное ревью идёт).
- **Вопросы пользователю:** —

### 2026-10-15 — S2.10 S2.10 — пилот: журнал, опрос, отчёт — готова
- **Сделано:** Инструменты пилота без сервера: всё в браузере участника, результаты — файлом, сводка — скриптом.
- **Файлы:** src/lib/pilot/report.ts, scripts/pilot-report.ts, src/client/survey.ts, src/components/pedagogy/{LessonSurvey,Pilot}.astro, src/client/derivation.ts, docs/pilot/README.md, tests/e2e/pilot.spec.ts
- **Проверка:** lint, astro check, vitest 262, validate, check_consistency, build, e2e 170 passed (axe чисто)
- **Отклонения от плана и решения:** Пилот запускает пользователь: набрать 6–10 участников и разослать ссылку с ?pilot=1 (docs/pilot/README.md).
- **Следующий шаг:** S2.11 — ревью среза.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.09 S2.09 — лабораторные в CI и кнопки открытия — готова
- **Сделано:** Единый источник кода урока и лабораторной; публикация для Colab — из этого же репозитория.
- **Файлы:** code/mlf/snippets.py, code/tests/test_snippets.py, scripts/build_notebooks.py, notebooks/src/la/normal_equations.py, notebooks/la/normal_equations.ipynb, tests/e2e/lesson-v1.spec.ts
- **Проверка:** pytest 55, сборка лабораторных + nbmake, git diff notebooks/ после сборки — только ожидаемые правки, check_consistency, build, e2e V.1 и Python 20 passed
- **Отклонения от плана и решения:** Решение пользователя «публичный репозиторий или отдельный» не понадобилось: репозиторий уже публичный. Ссылка — на main, а не на тег релиза: тегов пока нет; переключить в S2.12 после первого релиза.
- **Следующий шаг:** S2.10 — пилот: журнал, опрос, отчёт.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.13 S2.13 — игра «Байес-детектив» — готова
- **Сделано:** Вторая игра среза; GameShell обобщён: счёт — `view.stats`, действия в журнал — `view.actions`. На телефоне текущая улика повторяется над бегунком.
- **Файлы:** src/games/bayes-detective/*, src/pages/games/bayes-detective.astro, src/games/_engine/GameShell.tsx, src/styles/games.css, tests/e2e/bayes-detective.spec.ts
- **Проверка:** lint, astro check, vitest 257, validate, build, e2e 164 passed (axe чисто); скриншоты 1440/390 — правки по ревью внесены
- **Отклонения от плана и решения:** Нет.
- **Следующий шаг:** S2.09 — лабораторные в CI и кнопки открытия.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.08 S2.08 — уроки I.4 и III.3 — готова
- **Сделано:** Два урока с виджетами, формулами в реестре и параметрическими задачами; итоговые проверки ставят «знаю». Попутно: типограф видит абзац целиком (кавычки вокруг формул), матрицы в условиях генераторов — smallmatrix в строке, sample: simplex для проверки вероятностных формул.
- **Файлы:** content/courses/foundations/{linear-algebra/matrix-as-map,probability/bayes}.mdx, src/widgets/{la/grid-map,prob/bayes-grid}/*, content/formulas/{rules/matvec-columns,rules/matmul-composition,prob/bayes}.yaml, src/lib/exercises/generators/{la,prob}.ts, code/snippets/prob/bayes.py, tests/e2e/lesson-{i4,iii3}.spec.ts
- **Проверка:** lint, astro check, vitest 249, pytest 48, validate, check_consistency, build, e2e 160 passed (axe чисто); content-review — правки внесены; скриншоты 1440/390 без горизонтальной прокрутки
- **Отклонения от плана и решения:** Игра «Байес-детектив» из карточки III.3 — не в этой задаче (в плане её нет), записать в план отдельно. Длинный \\text в условии формулы ломал ширину на телефоне — условия в карточке пишем короткой формулой, слова — в why.
- **Следующий шаг:** S2.09 — лабораторные в CI и кнопки открытия.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.07 S2.07 — игра «Матрица-пазл» — готова
- **Сделано:** Игра по контракту с чистой моделью и оболочкой GameShell; уровень проходится только с клавиатуры, axe чисто. Попутно: `_kit/Polygon`, `GameEvent` в журнале, общий `Rng` в контракте игр; S1.14 отмечена — этап 1 слит в main (PR #1).
- **Файлы:** src/games/_engine/GameShell.tsx, src/games/matrix-puzzle/*, src/pages/games/matrix-puzzle.astro, src/styles/games.css, src/widgets/_kit/Polygon.tsx, tests/e2e/matrix-puzzle.spec.ts
- **Проверка:** lint, astro check, vitest 235 (11 игры, fast-check), validate, build, e2e 146 passed (axe чисто); design-critique и accessibility-review по скриншотам — правки внесены
- **Отклонения от плана и решения:** Паузы в GameShell нет: ни одна игра пока не использует время (tick). В прототипе уровень «сжатие в линию» был недостижим шагом 1 — здесь шаг 0.5. Строка уровня поднята над полем по итогам ревью (мобильный).
- **Следующий шаг:** S2.08 — уроки I.4 и III.3.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.06 S2.06 — урок V.1 — готова
- **Сделано:** Первый урок в MDX: 4 цикла с проверками, 3 формулы из реестра с выводами, ячейка Python (θ закреплено тестом), итоговая проверка ставит «знаю». Маршрут урока: `lead` и заметка CS229 из frontmatter, тексты через `lessonText` (без 113 предупреждений), таблицы в прокручиваемой обёртке, маркеры списков.
- **Файлы:** content/courses/foundations/bridge/linear-regression.mdx, content/formulas/{la/residual-orthogonality,stat/linreg-likelihood}.yaml, content/concepts/{prob,stat}.yaml, src/pages/[course]/[module]/[lesson].astro, src/lib/content/cs229.ts, tests/e2e/lesson-v1.spec.ts
- **Проверка:** validate, pytest (35), vitest 224, lint, astro check, build, e2e 140 passed (axe чисто), check_consistency; content-review — правки внесены; скриншоты 1440/390 без горизонтальной прокрутки
- **Отклонения от плана и решения:** Игра «Подгони прямую» — этап 3 (S3), в уроке пока не упоминается. Исправлено попутно: текст урока попадал в слот intro (выражение со slot), слипались ссылки-обоснования в шагах вывода, матрицы в условиях генераторов — выключными формулами (версии 2). sample: positive для скаляров в проверке формул.
- **Следующий шаг:** S2.07 — игра «Матрица-пазл».
- **Вопросы пользователю:** —

### 2026-10-15 — S2.05 S2.05 — Python в уроке — готова
- **Сделано:** Воркер, очередь и «Стоп» (`src/python/`), компоненты `components/python/`, регионы сниппетов (`lib/content/snippets.ts`) с проверкой в валидаторе, подсветка «карандашом» при сборке, COOP/COEP в dev и preview, кэш Pyodide в CI.
- **Файлы:** scripts/fetch-pyodide.ts, src/python/*, src/components/python/*, src/lib/content/snippets.ts, src/markdown/core/python.ts, src/styles/python.css, tests/e2e/python.spec.ts
- **Проверка:** lint, astro check, vitest 218, validate, build, e2e 130 passed (axe чисто), pytest code/, сборка лабораторных, check_consistency; design-critique и accessibility-review по скриншотам — правки внесены
- **Отклонения от плана и решения:** jsDelivr закрыт в этой сети — numpy извлекается из архива релиза на GitHub (fallback в скрипте). Кнопка JupyterLite скрыта до своей сборки (этап 3, notebooks/README.md). Сверх плана: правка кода в ячейке (PRIMM «измени»). Компоненты ячейки — .astro + скрипт, не React (src/README.md обновлён).
- **Следующий шаг:** S2.06 — урок V.1.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.04 S2.04 — галочка «знаю» — готова
- **Сделано:** Логика в `lib/progress/marks.ts`, стор в `lib/state/marks.ts`, клиент `client/know.ts`, компонент `ProgressFile`; итоговая проверка демо-урока ставит отметку сама.
- **Файлы:** src/lib/progress/marks.ts, src/lib/state/marks.ts, src/client/know.ts, src/components/layout/ProgressFile.astro, tests/e2e/know.spec.ts, eslint.config.js
- **Проверка:** lint, astro check, vitest 199, validate, build 127 страниц, e2e 122 passed (axe чисто)
- **Отклонения от плана и решения:** Правило слоёв: клиенту разрешён `import type` из сборочных модулей (`dependency.kind: value`), фикстура `ok-type-import-build.ts`. Сообщение «Урок отмечен» — через `queueMicrotask`, чтобы его не затирал отзыв упражнения.
- **Следующий шаг:** S2.05 — Python в уроке (Pyodide в Web Worker, PyCell, PyCode, OpenIn).
- **Вопросы пользователю:** —

### 2026-10-15 — S2.03 движок упражнений — готова
- **Сделано:** src/lib/math/rng.ts (mulberry32), src/lib/exercises/{types,parse,check}.ts, generators/{la,index}.ts (det2, matmul2, slope3, shapes), src/markdown/core/inline.ts (renderInline, inlineText), src/components/pedagogy/{Exercise,ExerciseSet}.astro, src/client/exercise.ts, src/lib/state/journal.ts, стили в pedagogy.css, раздел «Упражнения» на /lab. Тесты: exercises.test.ts (разбор «0,5», «−3/4», «1e-3»; проверки; детерминизм генераторов), inline.test.ts, tests/e2e/exercise.spec.ts (все типы с клавиатуры, журнал, итоговая проверка).
- **Файлы:** src/lib/math/rng.ts, src/lib/exercises/*, src/markdown/core/inline.ts, src/components/pedagogy/{Exercise,ExerciseSet}.astro, src/client/exercise.ts, src/lib/state/journal.ts, src/styles/pedagogy.css, src/pages/lab.astro, tests/e2e/exercise.spec.ts
- **Проверка:** vitest 192, lint, astro check 0, build, e2e 114 (axe /lab в обеих темах)
- **Отклонения от плана и решения:** KaTeX не уходит в браузер: «Ещё задача» переключает заранее собранные варианты (по умолчанию 8), а не генерирует новые на клиенте — набор вариантов конечен. Варианты и поля, подпись которых — одна формула, получают aria-label из текста MathML (axe не читает MathML). Расхождения «знаю» ↔ итоговая проверка модуля — после S2.04.
- **Где остановился:** —
- **Следующий шаг:** S2.04.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.02 виджет «Подгонка прямой» — готова
- **Сделано:** src/widgets/la/fit-line/{model.ts,model.test.ts,FitLine.tsx,index.ts,README.md,data.json}, src/components/widgets/FitLine.astro, scripts/export_widget_data.py (data.json виджетов сайта), code/tests/test_normal_equations.py::test_widget_export_matches_generator, tests/e2e/fit-line.spec.ts; FitLine в lessonComponents; демо-урок использует виджет вместо заглушки.
- **Файлы:** src/widgets/la/fit-line/*, src/components/widgets/FitLine.astro, src/components/pedagogy/index.ts, scripts/export_widget_data.py, code/tests/test_normal_equations.py, tests/e2e/fit-line.spec.ts, src/pages/demo/lesson.astro
- **Проверка:** vitest 163 (θ* = (0.798, 0.548), J(2.5, 0.25) = 5.23, J(θ*) = 1.466), pytest 28, lint, astro check 0, build, e2e 100 (крайние значения ползунков — всё внутри области графика, подписи не ниже оси; минимум; сброс; подсветка из формулы)
- **Отклонения от плана и решения:** Нижний предел подписей на рисунке поднят до 12 px от оси: индекс опускается ниже базовой линии и вылезал на 1.5 px. Ползунки показывают три знака (θ* в тексте урока — с тремя).
- **Где остановился:** —
- **Следующий шаг:** S2.03.
- **Вопросы пользователю:** —

### 2026-10-15 — S2.01 набор widgets/_kit — готова
- **Сделано:** src/widgets/_kit/* (логика layout/clip/format/scrub + 10 элементов + KitDemo, README), src/styles/kit.css, раздел «Набор для рисунков» на /lab (остров client:visible). Тесты: kit.test.ts (шкалы, клетка совпадает с делениями при 300–1200 px, обрезка Лианга — Барски, подписи, клавиатура), render.test.tsx (SSR: viewBox, clipPath, подписи, ARIA), e2e: стрелки и Shift+стрелка, End, прямая вне графика без подписи, подсветка X из рисунка в формулах. Зависимости: d3-scale 4.0.2, @nanostores/react 2.0.1.
- **Файлы:** src/widgets/_kit/*, src/styles/kit.css, src/pages/lab.astro, tests/e2e/lab.spec.ts
- **Проверка:** lint, astro check 0, vitest 156, build, e2e 93
- **Отклонения от плана и решения:** Подпись прямой сдвигается вниз с учётом наклона и ширины подписи — иначе на узком рисунке налезает на линию (в прототипе отступ был постоянный). Ellipse рисуется матрицей преобразования единичной окружности (разные масштабы осей) с vector-effect: non-scaling-stroke.
- **Где остановился:** —
- **Следующий шаг:** S2.02.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.13 Подключение Cloudflare — ждёт пользователя
- **Сделано:** пользователь создал проект Workers `machine-course` (не Pages), продакшен — `main`. ADR 0005 (Workers со статическими ассетами) заменяет 0003. `wrangler.jsonc` отдаёт `dist/`, `public/_headers` без изменений. В `main` положена заглушка (`placeholder/`, коммит 5321d89); ветка слила `main` и убрала заглушку, так что слияние ветки в `main` пройдёт без конфликтов.
- **Файлы:** wrangler.jsonc, docs/adr/0005-hosting-workers.md, README.md (раздел «Хостинг»), docs/implementation/context/{site-foundation,00-project}.md
- **Проверка:** npm run build, `npx wrangler deploy --dry-run`, `wrangler dev` + curl -I (COOP/COEP, кэш /_astro/*), npm test, lint, astro check
- **Отклонения от плана и решения:** Pages → Workers (так создала проект панель Cloudflare). Build command `npm run build` общий для веток: сборки `main` падают до слияния (в заглушке нет package.json) — пользователь согласен.
- **Где остановился:** заголовки на живом сайте не проверены — сеть среды не пускает к *.workers.dev.
- **Следующий шаг:** S2.01 (S1.14 ждёт согласия на pull request).
- **Вопросы пользователю:** прислать адрес сайта или скриншот сборки ветки, если упадёт.

### 2026-10-14 — S1.14 итог этапа 1 — нужен пользователь
- **Сделано:** Этап 1 (S1.01–S1.12, кроме S1.13): Astro 7 + React-острова, Tailwind 4 из токенов, линтеры со слоями и токенами, раскладка урока с полями и оглавлением с галочками «знаю», коллекции и Zod-схемы всего content/, KaTeX-конвейер с ролями символов и типографом, валидатор контента, педагогические компоненты (Note, Block, Prereqs, Formula, Derivation), витрина /lab, CI (ci.yml, visual.yml, weekly.yml), заголовки Cloudflare Pages. Проверки: 135 юнит-тестов, 88 e2e с axe в обеих темах на 1440 и 390 px, валидатор, pytest, лабораторные. Скриншоты — docs/implementation/screens/stage1-*.png.
- **Файлы:** docs/implementation/screens/stage1-lab-light.png, docs/implementation/screens/stage1-lesson-light.png
- **Проверка:** все команды CI локально, код выхода 0
- **Отклонения от плана и решения:** Ветка — docs/course-analysis, а не impl/stage-1: среда разрешает пуш только в неё. Открыто: S1.13 (подключить Cloudflare Pages — пользователь), эталоны визуальной регрессии (первый прогон visual.yml с update=true), версии GitHub Actions не сверены.
- **Где остановился:** ждёт ответа о pull request; агент продолжает этап 2 (S2.01)
- **Следующий шаг:** S2.01.
- **Вопросы пользователю:** Открыть pull request docs/course-analysis → main с этапом 1? Подключите Cloudflare Pages по README («Хостинг»), если ещё не подключили.

### 2026-10-14 — S1.11 CI — готова
- **Сделано:** .github/workflows/ci.yml, .github/workflows/weekly.yml; раздел «CI» в context/testing-ci.md. Локально теми же командами: npm ci, lint, check, test (135), validate, build, CI=true test:e2e (88), pytest (27), build_notebooks + git diff notebooks/ + nbmake, check_consistency.
- **Файлы:** .github/workflows/{ci,weekly}.yml, docs/implementation/context/testing-ci.md
- **Проверка:** все команды workflow выполнены локально, код выхода 0
- **Отклонения от плана и решения:** Workflow ещё ни разу не запускались на GitHub: ветка не main, а workflow_dispatch виден только из main — первый прогон будет на pull request. Версии actions (checkout@v4, setup-node@v4, setup-python@v5, upload-artifact@v4) не сверены с последними релизами: доступ к чужим репозиториям в этой сессии закрыт. S1.12 уже сделана другой сессией; S1.13 ждёт пользователя — следующей агентской задачей идёт S1.14 (итог этапа) или этап 2.
- **Где остановился:** —
- **Следующий шаг:** S1.14 (S1.13 ждёт пользователя).
- **Вопросы пользователю:** —

### 2026-10-14 — S1.10 страница /lab и визуальные тесты — готова
- **Сделано:** src/pages/lab.astro, src/styles/lab.css, src/design-system/tokens/read.ts (значения тем, контраст WCAG), tests/unit/tokens.test.ts (текст ≥ 4.5:1, рамки ≥ 3:1 в обеих темах, два блока тёмной темы совпадают), tests/e2e/lab.spec.ts, tests/visual/lab.spec.ts (VISUAL=1), playwright.config: testDir tests, snapshotPathTemplate, updateSnapshots none в CI; .github/workflows/visual.yml.
- **Файлы:** src/pages/lab.astro, src/styles/lab.css, src/design-system/tokens/read.ts, tests/unit/tokens.test.ts, tests/e2e/lab.spec.ts, tests/visual/lab.spec.ts, playwright.config.ts, .github/workflows/visual.yml
- **Проверка:** lint, astro check 0, vitest 135, build, e2e 88 (axe /lab в обеих темах, 1440 и 390 px)
- **Отклонения от плана и решения:** Эталонов скриншотов в репозитории ещё нет: их снимает workflow visual.yml с update=true (артефакт visual-baselines) — после первого прогона CI их нужно закоммитить; до этого job только предупреждает. Ловушка: маленький CSS страницы Astro встраивает <style> раньше общей таблицы — без строки порядка слоёв base (сброс Tailwind) перекрывал компоненты.
- **Где остановился:** —
- **Следующий шаг:** S1.11.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.09 педагогические компоненты — готова
- **Сделано:** src/components/pedagogy/* (Note, Block, Prereqs, Formula, Derivation, SymbolLegend — теперь фраза «где X — …» с кнопками, Tex, index.ts), src/lib/content/registry.ts, src/client/{tabs,derivation}.ts, src/styles/pedagogy.css, класс .js в <head>; маршрут урока рендерит MDX из коллекции lessons; f.normal-equations: \sym во всех шагах и условии; texToText для aria-label легенды; tests/e2e/pedagogy.spec.ts.
- **Файлы:** src/components/pedagogy/*, src/lib/content/registry.ts, src/client/{tabs,derivation,scrollable}.ts, src/styles/{pedagogy,math}.css, src/pages/demo/lesson.astro, src/pages/[course]/[module]/[lesson].astro, content/formulas/calc/normal-equations.yaml, tests/e2e/pedagogy.spec.ts
- **Проверка:** lint, astro check 0, vitest 107, validate, pytest 27, build, e2e 66 (вкладки стрелками, шаги вывода, раскрытие правила, axe в обеих темах на 1440 и 390 px); скриншоты сверены с прототипом
- **Отклонения от плана и решения:** Ловушки: в атрибуте tex="…" .astro обрабатывает escape-последовательности (\t → табуляция) — только String.raw; aria-label на div без роли запрещён axe — у прокручиваемой формулы role="group" (это и сбой axe на /demo/math, найденный в S1.12). Скрытие шагов и вкладок — под классом .js (без JS видно всё). package-lock: нормализация флагов dev после npm install в хуке старта.
- **Где остановился:** —
- **Следующий шаг:** S1.10.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.12 Деплой: подготовка — готова
- **Сделано:** public/_headers (COOP/COEP, immutable для /_astro/* и /py/*), e2e hosting.spec.ts (все запросы на свой origin, 5 страниц × 2 проекта), юнит headers.test.ts, инструкция подключения Cloudflare Pages в README. Пробовали Vercel — пользователь вернул Cloudflare, ADR 0003 в силе.
- **Файлы:** public/_headers, tests/e2e/hosting.spec.ts, tests/unit/headers.test.ts, README.md
- **Проверка:** npm test, lint, astro check, build + test -f dist/_headers, e2e hosting
- **Отклонения от плана и решения:** сделана до S1.11 (CI) по просьбе пользователя. Создать проект из облачной сессии нельзя: сеть среды блокирует api.cloudflare.com и *.pages.dev, токена нет. Найдено, не исправлено: axe «math» на mobile падает и до этих изменений — aria-prohibited-attr на .katex-display (S1.07, scrollable.ts).
- **Где остановился:** —
- **Следующий шаг:** S1.13 — пользователь подключает Cloudflare Pages; агенту — S1.09.
- **Вопросы пользователю:** подключить репозиторий в Cloudflare Pages по README.

### 2026-10-14 — S1.08 валидатор контента — готова
- **Сделано:** src/lib/content/validate.ts (validateContent(root) → проблемы «файл: где: что»), scripts/validate-content.ts, npm run validate = tsx; тесты validate.test.ts: текущий content/, база и 13 случаев tests/fixtures/validate/cases/*. Граф понятий дополнен (nota.yaml, calc.yaml, ml.yaml, la.yaml: +15), иначе формулы ссылались на несуществующие ID. Зависимости: tsx 4.23.15, remark-mdx 3.1.1.
- **Файлы:** src/lib/content/validate.ts, scripts/validate-content.ts, src/lib/content/validate.test.ts, tests/fixtures/validate/**, content/concepts/*.yaml, package.json
- **Проверка:** npm run validate (26 TeX, ошибок нет), vitest 106, lint, astro check 0, build
- **Отклонения от плана и решения:** «≤ 3 цветных ролей» гарантирует схема (цветных ролей ровно три: data, param, target), фикстуру на это сделать нельзя — вместо неё проверка «одно имя — одна роль» (role-conflict). Голые символы проверяются только в формулах, где уже есть \sym: в формулах без ролей подсветки нет и голые символы допустимы.
- **Где остановился:** —
- **Следующий шаг:** S1.09.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.07 Markdown-конвейер, KaTeX, подсветка символов — готова
- **Сделано:** src/markdown/core/{katex,typograf,plugins}.ts: assignRoles (\sym{name} → \symr{name}{слот} по symbols), renderTex для компонентов, remarkSymbolRoles (меняет и data.hChildren — иначе mdast-util-math рисует исходный TeX), rehypeFailOnMathErrors, rehypeTypograf. astro.config: markdown.processor = unified(), smartypants выключен. KaTeX 0.19 один на проект (overrides). src/lib/state/highlight.ts, src/client/symbols.ts, src/client/scrollable.ts (tabindex у прокручиваемых формул), SymbolLegend.astro, src/styles/math.css, демо /demo/math/.
- **Файлы:** src/markdown/core/*, astro.config.mjs, src/lib/state/highlight.ts, src/client/{symbols,scrollable}.ts, src/components/pedagogy/SymbolLegend.astro, src/styles/math.css, src/pages/demo/{math.astro,_math.mdx}, tests/e2e/math.spec.ts, docs/adr/0001-site-stack.md
- **Проверка:** vitest 86 (14 — конвейер: роли, блокировка \href/\url/\htmlStyle/\htmlId/\includegraphics, ошибки TeX, типограф), lint, astro check 0, build, e2e 54 (подсветка мышью и с легенды, axe; mobile-axe прогнан 4 раза подряд), pytest 27
- **Отклонения от плана и решения:** Недоверенные команды KaTeX не роняют рендер, а показываются красным текстом без ссылок и стилей; запрет их в контенте — задача валидатора S1.08. Stylelint: разрешено подчёркивание inset 0 -Npx currentColor (подсветка символа цветом роли). Флейк axe scrollable-region на 390 px: формула шире блока на 1 px из-за округления — порог без допуска. План и журнал записаны отдельным коммитом (скрипт плана упал на обратном слеше).
- **Где остановился:** —
- **Следующий шаг:** S1.08.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.06 коллекции контента и схемы — готова
- **Сделано:** src/lib/content/schemas.ts (вкл. запрет управляющих символов в TeX — ловушка двойных кавычек YAML, проверку подцелей и check у шагов вывода), src/lib/content/files.ts (readYaml/validate/validateList с ошибкой «файл: поле: причина»), src/content.config.ts (свои загрузчики понятий и переименований), schemas.test.ts, tests/fixtures/content/*. Типы: Rule.corollary (уже было в YAML), LessonFrontmatter, GlossaryEntry, Redirects. @types/node 22, yaml 2.9.1.
- **Файлы:** src/lib/content/{schemas,files,types}.ts, src/content.config.ts, src/lib/content/schemas.test.ts, tests/fixtures/content/*, docs/implementation/context/content-pipeline.md
- **Проверка:** vitest 72 passed, astro check 0, lint, build (битый контент роняет сборку с файлом и полем — проверено вручную), e2e 45, pytest 27, check_consistency
- **Отклонения от плана и решения:** Уроков MDX пока нет: сборка предупреждает «No files found matching */*/*.mdx» — уйдёт с первым уроком (S2).
- **Где остановился:** —
- **Следующий шаг:** S1.07.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.05 раскладка: шапка, оглавление, урок с полями — готова
- **Сделано:** Коллекции courses и modules (src/content.config.ts, раньше S1.06), дерево курса src/lib/content/catalog.ts с тестами; номер курса в каталоге — поле number в course.yaml. Компоненты layout (шапка, оглавление, Know, иконки), src/client/layout.ts, src/styles/layout.css, токен --header-height. Страницы: каталог, курс, урок-заглушка, демо-урок. playwright.config.ts, tests/e2e (layout, axe, помощник скриншотов screens.spec.ts → test-screens/).
- **Файлы:** src/content.config.ts, src/lib/content/{catalog,collections}.ts, src/components/layout/*, src/layouts/*, src/client/layout.ts, src/styles/layout.css, src/pages/**, playwright.config.ts, tests/e2e/*
- **Проверка:** lint, vitest 20, astro check 0, build 125 страниц, e2e 45 passed (axe чистый в обеих темах), pytest 27, check_consistency без ошибок
- **Отклонения от плана и решения:** Отступления от прототипа: .wide без clear (заметка стоит рядом, а не сдвигает блок); линия полей и фон колонки оглавления — элементы, не псевдоэлементы и не градиент (axe проверяет контраст); без scrollIntoView в оглавлении (сдвигал стартовую точку Tab); при открытом оглавлении на 390 px текст inert, фокус на текущем уроке; scroll-padding под шапку. Astro 7 под агентом уводит preview в фон — в webServer флаг --ignore-lock. Галочки пока не сохраняются — S2.04.
- **Где остановился:** —
- **Следующий шаг:** S1.06.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.04 Линтеры — готова
- **Сделано:** eslint.config.js и stylelint.config.js; npm run lint = eslint + stylelint; 16 фикстур в tests/fixtures/lint/src (нарушения и разрешённые случаи); tests/unit/lint.test.ts — 10 проверок.
- **Файлы:** eslint.config.js, stylelint.config.js, tests/unit/lint.test.ts, tests/fixtures/lint/**, src/styles/base.css
- **Проверка:** npm run lint → exit 0; npm test → 12 passed
- **Отклонения от плана и решения:** eslint-plugin-jsx-a11y не поддерживает ESLint 10 — не ставили (доступность проверяет axe в e2e). handlebars поднят до 4.7.10 через overrides; у braces/micromatch (dev-зависимости линтеров) исправленной версии нет — риск принят: шаблоны задаём мы сами. Модель виджета для игр выделена путём файла (model.ts), а не категорией: в boundaries 7 категории в политиках не сработали.
- **Следующий шаг:** S1.05.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.03 Токены, Tailwind, шрифты, базовые стили — готова
- **Сделано:** src/styles/global.css (шрифты, theme.css, base.css); base.css — стили прототипа до «Шапки»; vitest.config.ts (тесты рядом с кодом и в tests/unit); тест tests/unit/tailwind-theme.test.ts компилирует фикстуру с bg-indigo-500 и bg-paper.
- **Файлы:** astro.config.mjs, vitest.config.ts, src/styles/*.css, tests/unit/tailwind-theme.test.ts, tests/fixtures/tailwind/sample.html
- **Проверка:** npm test → 2 passed; npm run build ok (43 woff2 локально, в CSS нет indigo); astro check → 0 ошибок
- **Отклонения от плана и решения:** Тесты Vitest — рядом с кодом (*.test.ts) и в tests/unit; e2e Playwright — в tests/e2e (*.spec.ts), Vitest их не подхватывает.
- **Следующий шаг:** S1.04.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.02 Хук старта облачной сессии — готова
- **Сделано:** Синхронный хук .claude/hooks/session-start.sh (только при CLAUDE_CODE_REMOTE=true): npm install, venv .venv с pip install -e code[dev], PATH через CLAUDE_ENV_FILE; зарегистрирован в .claude/settings.json.
- **Файлы:** .claude/hooks/session-start.sh, .claude/settings.json, context/testing-ci.md
- **Проверка:** чистый клон ветки → хук (34 с, exit 0) → npm run build ok, cd code && pytest → 27 passed, npm run lint ok
- **Отклонения от плана и решения:** npm install вместо npm ci в хуке — по рекомендации скилла (кэш контейнера); lockfile не меняется.
- **Следующий шаг:** S1.03.
- **Вопросы пользователю:** —

### 2026-10-14 — S1.01 Проект Astro — готова
- **Сделано:** Astro 7.3.8 с интеграциями React и MDX в корне; tsconfig strict; скрипты dev/build/preview/check/lint/test/test:e2e/validate (lint и validate — заглушки до S1.04 и S1.08); .nvmrc 22; команды в CLAUDE.md и 00-project.md.
- **Файлы:** package.json, package-lock.json, astro.config.mjs, tsconfig.json, src/pages/index.astro, .gitignore
- **Проверка:** npm ci && npm run build && npx astro check && npm test && npm run test:e2e && npm run validate && npm run lint → exit 0; astro check — 0 ошибок
- **Отклонения от плана и решения:** Работаю в ветке docs/course-analysis, а не impl/stage-1: в этой облачной сессии разрешён пуш только в неё.
- **Следующий шаг:** S1.02.
- **Вопросы пользователю:** —

### 2026-10-14 — Каталог курсов: математика — предисловие, ML — восемь курсов
- **Сделано:** ADR 0004; `docs/program/catalog.md`; восемь курсов ML в `content/courses/*` (60 уроков, 55 обязательных) с программами `docs/program/<курс>/README.md`; полные карточки «Основ ML» (11 уроков) и проекты P1–P2; модуль V математики — 2 урока, редиректы старых уроков; этапы 7–9 плана; пакет `context/ml-courses.md`; нотация курсов ML; `scripts/check_consistency.py`. Прототип: каталог `courses.html`, урок ML `ml-lesson.html` с виджетом «Порог классификатора», шапка с текущим курсом.
- **Проверка:** `python scripts/check_consistency.py` → ok; `cd code && pytest` → 27 passed (числа урока ML закреплены `test_threshold.py`); прототип без ошибок в консоли, без горизонтальной прокрутки на 390 px.
- **Следующий шаг:** S1.01.
- **Вопросы пользователю:** порядок разработки курсов ML после «Основ» (по умолчанию: табличные данные, глубокое обучение, практикум, затем LLM, без учителя, RL, классические методы); лицензии наборов California Housing и др. — проверяются в задачах этапов.

### 2026-10-14 — Галочка «знаю» и каталог интерактивов
- **Сделано:** прогресс — одна булева галочка «знаю» на урок (`LessonMark` в `src/lib/content/types.ts`): ставит и снимает ученик, курс ставит её после итоговой проверки и диагностики; статус «начат» убран; уроки ★ не входят в счётчики (59 обязательных). Прототип: чекбоксы в оглавлении, на главной, в «Опирается на», «Знаю эту тему» в уроке, синхронизация и счётчики. Каталог `docs/program/interactives.md`; практика для V.2, V.3, V.4, V.6; игра «Почини backprop».
- **Проверка:** согласованность плана → ok; `pytest` → 24 passed; `nbmake` → 1 passed; axe (4 страницы × 2 темы × 1440/390) → 0 нарушений; на 390 px нет горизонтальной прокрутки.
- **Отклонения от плана и решения:** по замечаниям ревью исправлены старые нарушения доступности прототипа (имена кнопок символов, подпись поля, заметки `role="note"`, фокус прокручиваемых формул).
- **Следующий шаг:** S1.01.
- **Вопросы пользователю:** добавить ли игры-кандидаты для I.7 и III.10 (`docs/program/interactives.md`, «Пробелы»).

### 2026-10-14 — План пересмотрен: без поиска и повторений, галочки пройденных уроков
- **Сделано:** решение заказчика: поиска по сайту, интервальных повторений и уровней усвоения нет; прогресс — по урокам, пройденный урок — зелёная галочка в оглавлении слева, на главной и в «Опирается на». Этап 1 перенумерован (14 задач: линтеры, раздельный деплой, PR этапа), этап 2 — 12 задач; S3.08 «Поиск» удалена; у каждого модуля — итоговая проверка. Учтены замечания «холодного старта»: команды grep в `continue-plan`, точные версии пакетов, Playwright 1.56.1, COEP.
- **Проверка:** согласованность плана (61 урок, 48 задач, зависимости, пакеты, ссылки) → ok; `cd code && pytest` → 24 passed; `pytest --nbmake` → 1 passed; прототип: без ошибок в консоли, без горизонтальной прокрутки на 390 px.
- **Следующий шаг:** S1.01.
- **Вопросы пользователю:** влить `docs/course-analysis` в `main` до начала этапа 1 (рекомендуется).

### 2026-10-14 — План создан
- **Сделано:** проектирование завершено: программа (61 урок), соглашения, дизайн-система и прототип, формулы как данные с численной проверкой, пример лабораторной, план реализации, пакеты контекста, скилл `continue-plan`.
- **Проверка:** `cd code && pytest` → 24 passed; `pytest --nbmake` → 1 passed; прототип без ошибок в консоли, без горизонтальной прокрутки на 390 px.
- **Следующий шаг:** S1.01.
- **Вопросы пользователю:** открытые вопросы — `docs/analysis.md` §9 (не блокируют этап 1).
