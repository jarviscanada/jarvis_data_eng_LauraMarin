# Linux Cluster Monitoring Agent
1. Linux Cluster Monitoring Agent (Linux and SQL) In-progress
2. Core Java Apps In-progress
3. Python Data Analytics In-progress
4. Spring Boot Trading REST API In-progress
5. Javascript Front End In-progress
6. Cloud/DevOps In-progress

# Introduction
The Linux Cluster Monitoring Agent is a tool that allows users to monitor 

# Quick Start
- Start a psql instance using psql_docker.sh
- Create tables using ddl.sql
- Insert hardware specs data into the DB using host_info.sh
- Insert hardware usage data into the DB using host_usage.sh
- Crontab setup

# Implemenation
Discuss how you implement the project.
## Architecture
Draw a cluster diagram with three Linux hosts, a DB, and agents (use draw.io website). Image must be saved to the `assets` directory.

## Scripts
Shell script description and usage (use markdown code block for script usage)
- _psql_docker.sh_
- _host_info.sh_
- _host_usage.sh_
- _crontab_
- _queries.sql_ (describe what business problem you are trying to resolve)

## Database Modeling
The database, `host_data`, consists of two tables, `host_info` and `host_usage`.
The `host_info` table stores the hardware. hardware./nodes specifications are assumed to stay constant:
- `id`: Unique id number corresponding to each node, is a _primary key_ in the table and auto-incremented by PostgreSQL
- `hostname`:
- `cpu_number`:
- `cpu_architecture`:
- `cpu_model`:
- `cpu_mhz`:
- `L2_cache`:
- `total_mem`:
- `timestamp`:
The `host_usage` table contains the following information and is added to every minute by every node, in order to keep resource usage information upt-to-date and to track usage over time:
- `timestamp`:
- `host_id`:
- `memory_free`:
- `cpu_idel`:
- `cpu_kernel`:
- `disk_io`:
- `disk_available`:

# Test
How did you test your bash scripts DDL? What was the result?

# Deployment
How did you deploy your app? (e.g. Github, crontab, docker)

# Improvements
1. Create backup
2. Send out alerts
3. Create an automation script that will perform all of the steps in the usage section
