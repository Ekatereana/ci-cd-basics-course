# Модуль 05 · Kubernetes

**Мета модуля.** Студент тримає застосунок у кластері з конфігурацією, доступами й масштабуванням під навантаженням.

## Лекції

### Лекція 05.1 — Кластер і workloads

**Що покриваємо:**

- Архітектура: API server, scheduler, controller manager, kubelet
- Pod, ReplicaSet, Deployment; чому pod висить у Pending
- Private VPC і managed-кластер; multi-tenancy через vcluster
- kubectl як основний інструмент: get, describe, logs, events

**Лабораторна:** [Lab — перший деплой у кластер](./lab-1.md)

### Лекція 05.2 — Конфігурація і доступи

**Що покриваємо:**

- ConfigMaps і Secrets; External Secrets і Secret Manager як робочий варіант
- Service accounts та IAM: доступ pod до хмари без ключів у коді
- Параметризація під dev / stage / prod: Helm-чарти і Kustomize-оверлеї
- Requests і limits, QoS, OOMKilled проти CPU throttling; RBAC

**Лабораторна:** [Lab — конфігурація і три середовища](./lab-2.md)

### Лекція 05.3 — Життєвий цикл і масштабування

**Що покриваємо:**

- Probes: liveness, readiness, startup; graceful shutdown (preStop, SIGTERM)
- Стратегії релізу: rolling, blue-green, canary — ціна кожної
- HPA на осмисленій метриці; custom / external metrics, KEDA; cluster autoscaler

**Лабораторна:** [Lab — реліз без простою + автоскейл](./lab-3.md)

---

_Слайди й приклади коду лягають у цю теку в міру підготовки. Лаби — окремими файлами поруч._