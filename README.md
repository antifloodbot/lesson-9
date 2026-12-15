# Lesson 8-9 — CI/CD: Jenkins, Helm, Terraform, Argo CD

Terraform створює в AWS (`eu-north-1`) кластер EKS і встановлює в нього Jenkins та Argo CD.
Після коміту в репозиторій Django-застосунку нова версія потрапляє в кластер без ручних дій.

## Схема CI/CD

```mermaid
flowchart LR
    dev([Розробник]) -->|git push| app[(GitHub: lesson-4<br/>Django + Dockerfile)]

    subgraph eks [Кластер EKS]
        jenkins[Jenkins] -->|запускає под| agent[Агент:<br/>Kaniko + Git]
        argo[Argo CD] -->|синхронізує чарт| django[Django + PostgreSQL]
    end

    app -->|Poll SCM, 2 хв| jenkins
    agent -->|1. push образу| ecr[(Amazon ECR)]
    agent -->|2. commit нового тега в main| gitops[(GitHub: lesson-9<br/>charts/django-app)]
    gitops -->|перевірка раз на 60 с| argo
    ecr -->|pull образу| django
```

| Репозиторій | Що містить | Хто змінює |
|---|---|---|
| [lesson-4](https://github.com/antifloodbot/lesson-4), гілка `lesson-4` | Код Django і `Dockerfile` | Розробник |
| lesson-9 (цей), гілка `main` | `Jenkinsfile` і Helm-чарт, за яким стежить Argo CD | Jenkins оновлює тег образу |
| lesson-9 (цей), гілка `lesson-8-9` | Здача домашнього завдання | Розробник |

Етапи пайплайна ([Jenkinsfile](Jenkinsfile)):

1. **Checkout app** — клонує застосунок і формує тег `<номер збірки>-<коміт>`, наприклад `12-a300995`.
2. **Build and push image** — Kaniko збирає образ із `Dockerfile` і пушить його в ECR.
3. **Update Helm chart** — записує тег у `charts/django-app/values.yaml` і пушить зміну в `main`.

Jenkins стежить лише за репозиторієм застосунку, тому його власні коміти в `main` не запускають нову збірку.

## Структура проєкту

```
├── main.tf                  # Провайдери і підключення модулів
├── variables.tf             # Репозиторії, токен GitHub, тип нод
├── backend.tf               # Бекенд для стейту (S3 + DynamoDB)
├── outputs.tf               # Загальні виводи
├── Jenkinsfile              # Пайплайн
├── modules/
│   ├── s3-backend/          # S3-бакет і DynamoDB-таблиця для стейту
│   ├── vpc/                 # VPC, підмережі, NAT, маршрути
│   ├── ecr/                 # ECR-репозиторій
│   ├── eks/                 # Кластер, ноди, Metrics Server, EBS CSI driver
│   ├── jenkins/             # Jenkins: Helm-реліз, IAM-роль агента, job і credentials (JCasC)
│   └── argo_cd/             # Argo CD: Helm-реліз, секрети застосунку
│       └── charts/          # Helm-чарт з Application і Git-репозиторієм
└── charts/django-app/       # Helm-чарт застосунку
```

## Вимоги

- Terraform >= 1.5, AWS CLI v2, kubectl
- AWS-акаунт з правами на S3, DynamoDB, VPC/EC2, ECR, EKS, IAM
- Fine-grained токен GitHub: доступ лише до `lesson-9`, дозвіл **Contents: Read and write**
- Обидва репозиторії публічні, у `lesson-9` вже є гілка `main`

> ⚠️ EKS, ноди, NAT Gateway, EBS і балансувальник тарифікуються погодинно.
> Після перевірки видаліть ресурси (див. «Видалення»).

## Як застосувати Terraform

### 1. Токен GitHub

```bash
cp terraform.tfvars.example terraform.tfvars   # файл у .gitignore
# впишіть токен у terraform.tfvars
```

Якщо ви входите в AWS через `aws login` і Terraform відповідає `No valid credential sources found`,
передайте йому тимчасові ключі:

```bash
eval "$(aws configure export-credentials --format env)"
```

Вони діють обмежений час. Якщо термін сплив, відкрийте новий термінал і повторіть команду.

### 2. Створення ресурсів

Бакет для стейту створює цей же проєкт, тому перший запуск відбувається з локальним стейтом:

```bash
mv backend.tf backend.tf.disabled
terraform init
terraform apply

# Переносимо стейт у S3
mv backend.tf.disabled backend.tf
terraform init -migrate-state   # відповісти "yes"
```

Для наступних змін достатньо `terraform apply`.

### 3. Доступ до кластера

```bash
aws eks update-kubeconfig --region eu-north-1 --name "$(terraform output -raw eks_cluster_name)"
kubectl get nodes
kubectl get pods -n jenkins
kubectl get pods -n argocd
```

## Як перевірити Jenkins job

```bash
terraform output -raw jenkins_admin_password; echo
kubectl -n jenkins port-forward svc/jenkins 8080:8080
```

1. Відкрийте http://localhost:8080 і увійдіть як `admin`.
2. Job `django-app` створено автоматично. Перша збірка стартує сама приблизно через 2 хвилини
   після запуску Jenkins. Вручну: **Build Now**.
3. Усі три етапи мають бути зеленими.

Результат збірки:

```bash
# Образ в ECR
aws ecr list-images --region eu-north-1 --repository-name "$(terraform output -raw ecr_repository_name)"

# Коміт Jenkins з новим тегом
git fetch origin && git log origin/main --oneline -3
```

## Як побачити результат в Argo CD

```bash
terraform output -raw argocd_admin_password; echo
kubectl -n argocd port-forward svc/argocd-server 8081:80
```

1. Відкрийте http://localhost:8081 і увійдіть як `admin`.
2. Застосунок `django-app` має статуси **Synced** і **Healthy**.

До завершення першої збірки поди Django мають статус `ImagePullBackOff`: у чарті ще стоїть тег `none`.
Після коміту Jenkins застосунок оновиться сам.

```bash
kubectl -n argocd get application django-app
kubectl -n django-app get pods,svc,hpa

# Який образ запущено
kubectl -n django-app get deploy django-app -o jsonpath='{.spec.template.spec.containers[0].image}'; echo

# Сторінка застосунку: "Connected to PostgreSQL: ..."
HOST=$(kubectl -n django-app get svc django-app -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl "http://$HOST"
```

DNS-ім'я балансувальника починає працювати через кілька хвилин після створення.

### Перевірка всього ланцюжка

Зробіть коміт у `lesson-4` (наприклад, змініть текст у `core/views.py`) і запуште його.
Jenkins збере образ і оновить тег, після чого Argo CD розгорне нову версію.

## Основні рішення

- **Доступ до ECR без ключів.** Под агента отримує IAM-роль через ServiceAccount (IRSA). Роль дозволяє push лише в один репозиторій.
- **Jenkins і Argo CD не відкриті в інтернет.** Вони не мають TLS, а Jenkins зберігає токен GitHub, тому доступ лише через `port-forward`.
- **Секретів немає в Git.** Паролі генерує Terraform і зберігає як Kubernetes Secret. Вони є у стейті, тому бакет приватний і зашифрований.
- **`image.repository` передає Terraform** через параметри Application, а Jenkins змінює лише тег.
- **Ноди `m7i-flex.large`.** Вони доступні на безкоштовному плані AWS, а 8 ГБ пам'яті вистачає для Jenkins, Kaniko та Argo CD.

Обмеження навчальної конфігурації: PostgreSQL зберігає дані в `emptyDir`, а образ з теми 4 запускає сервер розробки Django.

## Якщо щось не працює

| Симптом | Що зробити |
|---|---|
| Перша збірка впала до етапу Checkout, нові не стартують | Перевірте, що в репозиторії є гілка `main`, і натисніть **Build Now** |
| `403` під час `git push` | Токен не має Contents: Read and write на `lesson-9`. Змініть його в `terraform.tfvars`, виконайте `terraform apply` і `kubectl -n jenkins rollout restart statefulset jenkins` |
| `ImagePullBackOff` у `django-app` | Ще не завершилася перша успішна збірка Jenkins |
| Под Jenkins у статусі `Pending` | `kubectl -n jenkins describe pod jenkins-0`; перевірте, що PVC має статус `Bound` |

## Видалення

Спочатку видаляємо застосунок: його балансувальник створив Kubernetes, і без цього кроку VPC не видалиться.

```bash
kubectl -n argocd delete application django-app   # чекає видалення всіх ресурсів

# Переносимо стейт локально, бо destroy видаляє і S3-бакет
mv backend.tf backend.tf.disabled
terraform init -migrate-state   # відповісти "yes"
terraform destroy
mv backend.tf.disabled backend.tf
```
