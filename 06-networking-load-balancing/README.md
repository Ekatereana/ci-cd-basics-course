# Модуль 06 · Мережа і балансування навантаження

**Мета модуля.** Студент розуміє весь шлях запиту й налаштовує балансування, що не шле трафік у неготовий інстанс.

## Лекції

### Лекція 06.1 — Трафік від нуля до застосунку

**Що покриваємо:**

- Reverse / forward proxy, web server (Nginx, Caddy): хто за що відповідає
- Load balancing: L4 проти L7, алгоритми (round robin, least connections, power of two choices), health checks
- Sticky sessions, consistent hashing, таймаути, backpressure
- Kubernetes networking: Service, DNS, Ingress, Gateway API, TLS, NetworkPolicy
- Базові архітектури; service mesh оглядово — коли це зайва церемонія

**Лабораторна:** [Lab — балансувальник і health checks](./lab-1.md)

---

_Слайди й приклади коду лягають у цю теку в міру підготовки. Лаби — окремими файлами поруч._