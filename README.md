# AWX на одном хосте (k3s + AWX Operator)

Ansible-плейбук разворачивает [AWX](https://github.com/ansible/awx) через официальный [AWX Operator](https://github.com/ansible/awx-operator) поверх lightweight Kubernetes [k3s](https://k3s.io/).

## Требования

- Целевой хост: Linux x86_64, минимум **4 GB RAM**, **2 CPU**, **20 GB** диска
- На машине, с которой запускается Ansible: Python 3, `ansible-core` >= 2.14
- SSH-ключ `~/.ssh/id_ed25519_nopass` должен быть добавлен на целевой сервер для пользователя `root`

## Быстрый старт

```bash
cd /root/git/others/awx

ansible-galaxy collection install -r requirements.yml

ansible-playbook site.yml
```

После успешного выполнения в выводе Ansible будут URL, логин и пароль администратора.

По умолчанию AWX доступен по адресу:

`http://78.111.89.206:30080`

Логин: `admin`  
Пароль: берётся из Kubernetes secret и выводится в конце плейбука.

## Структура

```
awx/
├── ansible.cfg
├── site.yml
├── requirements.yml
├── inventory/
│   ├── hosts.yml
│   └── group_vars/all/main.yml
└── roles/awx/
    ├── defaults/main.yml
    ├── tasks/
    └── templates/
```

## Настройка

Основные переменные — в `inventory/group_vars/all/main.yml`:

| Переменная | По умолчанию | Описание |
|---|---|---|
| `awx_operator_version` | `2.19.1` | Версия AWX Operator |
| `awx_instance_name` | `awx` | Имя инстанса AWX |
| `awx_namespace` | `awx` | Kubernetes namespace |
| `awx_hostname` | `78.111.89.206` | Hostname/IP для ingress |
| `awx_exposure` | `nodeport` | `nodeport`, `loadbalancer` или `ingress` |
| `awx_nodeport_port` | `30080` | Порт NodePort |
| `k3s_version` | `v1.36.1+k3s1` | Версия k3s |

SSH-ключ задаётся в `inventory/hosts.yml` (`ansible_ssh_private_key_file`).

Для HTTPS через Traefik (встроен в k3s) можно переключить:

```yaml
awx_exposure: ingress
```

## Полезные команды на хосте

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml

kubectl -n awx get pods
kubectl -n awx get svc

# Пароль admin
kubectl -n awx get secret awx-admin-password -o jsonpath='{.data.password}' | base64 -d; echo
```

## Удаление

```bash
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
kubectl delete awx awx -n awx
kubectl delete -k /opt/awx/kustomize
/usr/local/bin/k3s-uninstall.sh
```
