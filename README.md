# Tools

Merged repository containing notes, scripts, and documentation for the following tools and technologies:

| Topic | Description |
|-------|-------------|
| [bash/](bash) | Bash scripts — deployment, networking, backups, cron automation |
| [celery/](celery) | Celery distributed task queue — async workers, task scheduling |
| [django/](django) | Django web framework notes — setup, patterns, ORM |
| [docker/](docker) | Docker — Dockerfiles, Compose, installation, usage |
| [flask/](flask) | Flask micro-framework notes |
| [git/](git) | Git version control — branching, workflows, tips |
| [mongodb/](mongodb) | MongoDB — NoSQL database notes and dev patterns |
| [mssql/](mssql) | Microsoft SQL Server — T-SQL, administration, backup |
| [python-ruby-scripts/](python-ruby-scripts) | Python & Ruby automation scripts |
| [rabbitmq/](rabbitmq) | RabbitMQ — message broker, queues, exchanges |

| [jenkins/](jenkins) | Jenkins CI/CD — pipelines, Jenkinsfile, docker integration |
| [puppet/](puppet) | Puppet configuration management — manifests, modules |
| [vault/](vault) | Vault by HashiCorp — secrets management, Consul clustering |
| [Zabbix/](Zabbix) | Zabbix monitoring — setup, templates, agent configuration |

## Structure

```
tools/
├── README.md
├── bash/
│   ├── README.md
│   └── scripts/
│       ├── backupdatabase.sh
│       ├── check_file_then.sh
│       ├── crontab
│       ├── fulldep.sh
│       ├── functions.sh
│       ├── listpdfigupper.sh
│       ├── networking.sh
│       ├── replace.sh
│       ├── s3backup-clean.sh
│       ├── simpledeploy.sh
│       └── viewcelerytasks.sh
├── celery/
│   └── README.md
├── django/
│   └── README.md
├── docker/
│   ├── Dockerfile
│   ├── Dockerfiles/
│   │   ├── Dockerfile.django
│   │   ├── Dockerfile.go
│   │   └── django-entrypoint.sh
│   ├── DockerCompose.md
│   ├── README.md
│   ├── installation.md
│   └── usage.md
├── flask/
│   └── README.md
├── git/
│   └── README.md
├── mongodb/
│   └── README.md
├── mssql/
│   └── README.md
├── python-ruby-scripts/
│   ├── README.md
│   ├── python/
│   │   ├── forn.py
│   │   ├── function.py
│   │   ├── githubexp.py
│   │   ├── imap-testadvanced.py
│   │   ├── imap_test.py
│   │   ├── oddeven.py
│   │   ├── python-scripts.py
│   │   ├── scrap.py
│   │   ├── socket-server.py
│   │   ├── socket.py
│   │   ├── subprocess_example.py
│   │   └── telnet_tester.py
│   └── ruby/
│       └── ruby-scripts.rb
└── rabbitmq/
    └── README.md
```

## Source Repositories

This repo was merged from the following GitHub repos under [@dirakx1](https://github.com/dirakx1):

- [dirakx1/Bash](https://github.com/dirakx1/Bash)
- [dirakx1/Docker](https://github.com/dirakx1/Docker)
- [dirakx1/Django-notes](https://github.com/dirakx1/Django-notes)
- [dirakx1/Mssql](https://github.com/dirakx1/Mssql)
- [dirakx1/Mongodb](https://github.com/dirakx1/Mongodb)
- [dirakx1/Flask](https://github.com/dirakx1/Flask)
- [dirakx1/Celery](https://github.com/dirakx1/Celery)
- [dirakx1/Rabbitmq](https://github.com/dirakx1/Rabbitmq)
- [dirakx1/Git](https://github.com/dirakx1/Git)
- [dirakx1/Python-Ruby-Scripts](https://github.com/dirakx1/Python-Ruby-Scripts)
- [dirakx1/Jenkins](https://github.com/dirakx1/Jenkins)
- [dirakx1/Puppet](https://github.com/dirakx1/Puppet)
- [dirakx1/Vault](https://github.com/dirakx1/Vault)
- [dirakx1/Zabbix](https://github.com/dirakx1/Zabbix)

