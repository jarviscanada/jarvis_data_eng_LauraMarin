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
Use markdown code block for your quick-start commands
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
- psql_docker.sh
- host_info.sh
- host_usage.sh
- crontab
- queries.sql (describe what business problem you are trying to resolve)

## Database Modeling
The database, host_data, consists of two tables, host_info and host_usage.
The host_info table stores the hardware. hardware./nodes specifications are assumed to stay constant:

The host_usage table contains the following information and is added to every minute by every node, in order to keep resource usage information upt-to-date and to track usage over time:

# Test
How did you test your bash scripts DDL? What was the result?

# Deployment
How did you deploy your app? (e.g. Github, crontab, docker)

# Improvements
Write at least three things you want to improve 
e.g. 
- handle hardware updates 
- blah
- blah
