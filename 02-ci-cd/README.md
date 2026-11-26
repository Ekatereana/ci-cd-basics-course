# Модуль 02 · CI/CD — Core · CI · CD

**Мета модуля.** Студент має автоматичний пайплайн, що інтегрує, перевіряє й доставляє застосунок, інфраструктуру та схему без ручних кроків, і чітко розрізняє CI від CD.

## Лекції

### Лекція 02.1 — Core — GitHub і Actions під капотом

**Що покриваємо:**

- Actions під капотом: події, контексти, вирази; що насправді запускає крок
- Runners: hosted проти self-hosted, коли потрібен свій; механізми авторизації раннера
- OIDC: доступ до хмари без довгоживучих ключів
- Зберігання секретів, маскування, fork PR не бачить секретів
- Environments і protection rules; hooks, pipelines, tags
- Reusable workflows і composite actions: одне визначення на багато репо

**Лабораторна:** [Lab — Core: reusable workflow + OIDC](./lab-1.md)

### Лекція 02.2 — CI — build, test, publish

**Що покриваємо:**

- Build: відтворювана збірка образу; кеш шарів і залежностей
- Test: піраміда, інтеграційні з реальною базою (Testcontainers), smoke після деплою; падіння тесту зупиняє збірку
- Publish у container registry; тегування, pull за digest, latest як пастка
- Docker Hub і технології реєстрів: GHCR проти Docker Hub, rate limits
- Скани образів і залежностей, security scans, supply chain

**Лабораторна:** [Lab — CI: test → build → publish](./lab-2.md)

### Лекція 02.3 — CD — доставка трьох потоків

**Що покриваємо:**

- Три потоки деплою: застосунок, infrastructure as code, schema as code — не строго послідовно
- Infrastructure as code у пайплайні: plan на pull request, apply на merge
- Schema as code: міграції як крок пайплайну, порядок відносно деплою
- GitHub secret management: секрети середовищ, промоушен без ребілду
- Build once, promote many: той самий digest у dev → stage → prod

**Лабораторна:** [Lab — CD: promotion без ребілду](./lab-3.md)

---

_Слайди й приклади коду лягають у цю теку в міру підготовки. Лаби — окремими файлами поруч._