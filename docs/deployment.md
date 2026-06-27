# Deployment Guide

## Production deployment

Deploy n8n behind a reverse proxy with HTTPS enabled.

## Docker Compose

Use a persistent volume for workflow data and credentials.

## Reverse proxy

A reverse proxy such as Nginx or Traefik can provide TLS termination and routing.

## Environment variables

Store all secrets in environment variables or a secret manager.

## Backups

Schedule regular backups of your workflow data and configuration.
