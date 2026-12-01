<!-- studio-header:start -->
<div align="center">

<a href="https://github.com/panghuli-studio"><img src="https://avatars.githubusercontent.com/u/314172019?v=4" alt="ppanel-script" width="88" height="88"></a>

# ppanel-script

**Panghuli Studio 派生仓库 · perfect-panel/ppanel-script**

<a href="#overview">项目介绍</a> · <a href="https://github.com/panghuli-studio/ppanel-script/issues">问题反馈</a> · <a href="#support">赞助</a>

<a href="https://github.com/perfect-panel/ppanel-script"><img src="https://img.shields.io/badge/upstream-perfect--panel%2Fppanel--script-8b5cf6?style=flat-square" alt="Upstream"></a>

</div>
<!-- studio-header:end -->

<a id="overview"></a>

## 上游项目

<div align="center">

<img width="160" src="https://raw.githubusercontent.com/perfect-panel/ppanel-assets/refs/heads/main/logo.svg">

<h1>PPanel Develop Environment</h1>

A Docker Compose stack that builds this fork's backend and frontend from source

English · [中文](./README.zh-CN.md)

</div>

This repository is **not an installer**. The upstream one-click `install.sh` was
removed: it ran this `compose.yaml`, which builds from sibling source checkouts and
so cannot work on a server that has only this repository. For a production-style
install use upstream [perfect-panel/ppanel-script](https://github.com/perfect-panel/ppanel-script).

### Local Development

`compose.yaml` brings up the whole stack on your machine. This is the `develop`
environment: everything runs locally, nothing is published, and there are no
hostnames — you reach it over `localhost`.

```bash
docker compose up -d
```

| Service | Address |
| --- | --- |
| Backend API | `http://localhost:8080` |
| Admin web | `http://localhost:3001` |
| User web | `http://localhost:3002` |
| PostgreSQL | `localhost:5432`, database `ppanel`, data in `./db` |
| Redis | `localhost:6379`, data in `./cache` |

Backend settings live in `config/ppanel.yaml`. The default administrator is
`admin@ppanel.dev` / `password` — change it before exposing this to anything.

## Everything is built from local source

All three services are built by compose from **sibling repositories**, not pulled
from upstream — `ppanel/*:latest` contains none of this fork's changes, so
developing against it means you are not running your own code at all.

```
~/github/phenix3443/ppanel/
├── ppanel-script/     ← you are here
├── ppanel-server/
└── ppanel-frontend/
```

Override the paths if your layout differs:

```sh
PPANEL_SERVER_PATH=/path/to/server PPANEL_FRONTEND_PATH=/path/to/frontend \
  docker compose up -d --build
```

**Whatever branch each repo has checked out is what gets built.** Check out the
branch you want to verify, then rebuild:

```sh
docker compose up -d --build ppanel-server     # rebuild the backend only
docker compose up -d --build ppanel-admin      # rebuild the admin app only
```

For high-frequency frontend work `bun dev` (HMR) is far faster than rebuilding
an image; rebuild only when you need to check the packaged result.

`develop` has its own database and shares nothing with the `test` deployment.

## Upgrading from the MySQL stack

`./db` holds a MySQL data directory; Postgres refuses to initialise into a
non-empty directory and will fail to start. Local data is disposable:

```sh
docker compose down && rm -rf ./db && docker compose up -d
```

<a id="support"></a>

## 支持 Panghuli Studio 维护

<!-- studio-support:start -->
<div align="center">

<a href="https://github.com/sponsors/panghuli-studio"><img src="https://img.shields.io/badge/GitHub-Sponsors-30363d?style=for-the-badge&amp;logo=githubsponsors&amp;logoColor=EA4AAA" alt="GitHub Sponsors" height="28"></a>
<a href="https://paypal.me/phenix3443"><img src="https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&amp;logo=paypal&amp;logoColor=white" alt="PayPal" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=wechat"><img src="https://img.shields.io/badge/WeChat-07C160?style=for-the-badge&amp;logo=wechat&amp;logoColor=white" alt="WeChat Pay" height="28"></a>
<a href="https://panghuli-studio.github.io/.github/sponsor/?open=alipay"><img src="https://img.shields.io/badge/Alipay-1677FF?style=for-the-badge&amp;logo=alipay&amp;logoColor=white" alt="Alipay" height="28"></a>

</div>
<!-- studio-support:end -->
