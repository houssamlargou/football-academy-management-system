# Football Academy Management System - Backend Setup

## Overview
This backend is built with Laravel and runs inside a Docker-based development environment.

## Project Structure
- `backend/` → Laravel API
- `frontend/` → reserved for the future Vue.js application
- `docker-compose.yml` → root Docker services configuration
- `docker/php/Dockerfile` → custom PHP image with PostgreSQL support

## Technologies
- Laravel
- PHP 8.3
- PostgreSQL
- Docker
- pgAdmin

## Docker Services
The project uses the following services:
- `app` → PHP/Laravel container
- `db` → PostgreSQL container
- `pgadmin` → pgAdmin container

## PostgreSQL Configuration
The Laravel backend connects to PostgreSQL using the Docker service name:

```env
DB_CONNECTION=pgsql
DB_HOST=db
DB_PORT=5432
DB_DATABASE=fams
DB_USERNAME=user
DB_PASSWORD=2222