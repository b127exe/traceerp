
<div align="center">
    <a href="https://frappe.io/erpnext">
	<img src="./erpnext/public/images/erpnext-logo.png" alt="Trace ERP Logo" height="80px" width="80px"/>
    </a>
    <h2>Trace ERP</h2>
    <div align="center">
        <p>Powerful, Intuitive and Open-Source ERP System</p>
    </div>

[![Learn on Frappe School](https://img.shields.io/badge/Frappe%20School-Learn%20ERPNext-blue?style=flat-square)](https://frappe.school)<br><br>
[![CI](https://github.com/frappe/erpnext/actions/workflows/server-tests-mariadb.yml/badge.svg?event=schedule)](https://github.com/frappe/erpnext/actions/workflows/server-tests-mariadb.yml)
[![docker pulls](https://img.shields.io/docker/pulls/frappe/erpnext.svg)](https://hub.docker.com/r/frappe/erpnext)

</div>

<div align="center">
	<img src="./erpnext/public/images/v16/hero_image.png" alt="Trace ERP Hero Image"/>
</div>

<div align="center">
	<p>
	<a href="https://erpnext-demo.frappe.cloud/api/method/erpnext_demo.erpnext_demo.auth.login_demo">Live Demo</a>
	-
	<a href="https://frappe.io/erpnext">Website</a>
	-
	<a href="https://docs.frappe.io/erpnext/">Documentation</a>
	</p>
</div>

> **📦 Deployment:** end-to-end setup instructions for **development and production** live in
> [`trace_docker/DEPLOYMENT.md`](../trace_docker/DEPLOYMENT.md). Contributor and branding rules: [`AGENTS.md`](AGENTS.md).

## Trace ERP

100% Open-Source ERP System to help you run your business.

### Motivation

Running a business is a complex task - handling invoices, tracking stock, managing personnel, and other daily operations. In a market where software is sold separately to manage each of these tasks, Trace ERP does all of the above and more, for free.

### Key Features

- **Accounting**: All the tools you need to manage cash flow in your business, from recording transactions to summarizing and presenting financial reports.
- **Order Management**: Track inventory levels, replenish stock, manage sales orders, customers, suppliers, shipments, deliverables, and order fulfillment.
- **Manufacturing**: Simplifies production cycles, manage raw materials, exhibits capacity planning, facilitates subcontracting, and more!
- **Asset Management**: Track assets, depreciation, maintenance, and insurance. Covers every branch of your organization, all centralized in one place.
- **Projects**: Plan and execute internal and external projects efficiently. Track tasks, timesheets, and issues for every project.

<details open>

<summary>More</summary>
	<img src="https://erpnext.com/files/v16_bom.png">
	<img src="https://erpnext.com/files/v16_stock_summary.png">
	<img src="https://erpnext.com/files/v16_job_card.png">
	<img src="https://erpnext.com/files/v16_tasks.png">
</details>

### Under the Hood

- [**Frappe Framework**](https://github.com/frappe/frappe): A full-stack web application framework written in Python and JavaScript. The framework provides a robust foundation for building web applications, including a database abstraction layer, user authentication, and a REST API.

- [**Frappe UI**](https://github.com/frappe/frappe-ui): A Vue-based UI library, to provide a modern user interface. The Frappe UI library provides a variety of components that can be used to build single-page applications on top of the Frappe Framework.

## Production Setup

> **See [`trace_docker/DEPLOYMENT.md`](../trace_docker/DEPLOYMENT.md) for the full end-to-end production guide**
> (image build → `compose.custom.yaml` → site creation → login), and [`AGENTS.md`](AGENTS.md) for the
> docker workflow rules (snapshot sync, image tag `trace:develop`, compose project `trace`).

### Managed Hosting

You can try [Frappe Cloud](https://frappecloud.com), a simple, user-friendly, and sophisticated [open-source](https://github.com/frappe/press) platform to host Frappe applications reliably and securely.

It handles installation, setup, upgrades, monitoring, maintenance, and support of your Frappe deployments. It is a fully featured developer platform with an ability to manage and control multiple Frappe deployments.

<div>
	<a href="https://erpnext-demo.frappe.cloud/app/home" target="_blank" rel="noopener noreferrer">
		<picture>
			<source media="(prefers-color-scheme: dark)" srcset="https://frappe.io/files/try-on-fc-white.png">
			<img src="https://frappe.io/files/try-on-fc-black.png" alt="Try on Frappe Cloud" height="28" />
		</picture>
	</a>
</div>


### Self-Hosted
#### Docker

See [`trace_docker/DEPLOYMENT.md`](../trace_docker/DEPLOYMENT.md) for the complete Trace ERP Docker workflow, or the upstream [Frappe Docker Documentation](https://github.com/frappe/frappe_docker) for generic FAQ.

#### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose v2](https://docs.docker.com/compose/)
- [git](https://docs.github.com/en/get-started/getting-started-with-git/set-up-git)

> For Docker basics and best practices refer to Docker's [documentation](https://docs.docker.com)

### Try on your environment

> **⚠️ Disposable demo only**
>
> **This setup is intended for quick evaluation. Expect to throw the environment away.** You will not be able to install custom apps to this setup. For production deployments, custom configurations, and detailed explanations, see [`DEPLOYMENT.md`](../trace_docker/DEPLOYMENT.md).

First clone the repo:

```sh
git clone pers:b127exe/trace_docker.git
cd trace_docker
```

Then run:

```sh
docker compose -f pwd.yml up -d
```
Wait for a couple of minutes for the site to be created or check the `create-site` container logs before opening browser on port `8080`. (username: `Administrator`, password: `admin`)

See [Frappe Docker](https://github.com/frappe/frappe_docker/blob/main/docs/01-getting-started/03-arm64.md) for ARM based docker setup

## Development Setup

> **Recommended: follow [`trace_docker/DEPLOYMENT.md`](../trace_docker/DEPLOYMENT.md) Part A** — it is the
> tested, end-to-end development setup for this repository (dev container, bench, site `trace.localhost`,
> live-editing bind mount), including troubleshooting.

### Manual Install

The Easy Way: our install script for bench will install all dependencies (e.g. MariaDB). See https://github.com/frappe/bench for more details.

New passwords will be created for the Trace ERP "Administrator" user, the MariaDB root user, and the frappe user (the script displays the passwords and saves them to ~/frappe_passwords.txt).


### Local

To setup the repository locally follow the steps mentioned below:

1. Setup bench by following the [Installation Steps](https://frappeframework.com/docs/user/en/installation) and start the server
   ```
   bench start
   ```

2. In a separate terminal window, run the following commands:
   ```
   # Create a new site
   bench new-site erpnext.localhost
   ```

3. Get the Trace ERP app and install it

   ```
   # Get the Trace ERP app
   bench get-app https://github.com/frappe/erpnext

   # Install the app
   bench --site erpnext.localhost install-app erpnext
   ```

4. Open the URL `http://erpnext.localhost:8000/app` in your browser, you should see the app running

## Learning and Community

1. [Frappe School](https://school.frappe.com) - Learn Frappe Framework and ERPNext in their online courses
2. [Official documentation](https://docs.erpnext.com) - Learn ERPNext.
3. [Discussion Forum](https://discuss.frappe.io) - For queries and discussions.
4. [Telegram](https://t.me/erpnext) - For quick discussions.

## Contributing

1. [Issue Guidelines](https://github.com/frappe/erpnext/wiki/Issue-Guidelines)
2. [Report Security Issues](https://github.com/frappe/erpnext/wiki/Report-Security-Issues)
3. [Pull Request Requirements](https://github.com/frappe/erpnext/wiki/Pull-Request-Requirements)

## Logo and Trademark Policy

Please see our [Logo and Trademark Policy](TRADEMARK_POLICY.md).

<br />
<br />
<div align="center">
	<a href="https://frappe.io" target="_blank" rel="noopener noreferrer">
		<picture>
			<source media="(prefers-color-scheme: dark)" srcset="https://frappe.io/files/frappe-white.svg">
			<img src="https://frappe.io/files/frappe-logo.svg" alt="Frappe" height="28" />
		</picture>
	</a>
</div>
