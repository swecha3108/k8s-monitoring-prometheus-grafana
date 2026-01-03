\# Kubernetes Monitoring with Prometheus \& Grafana



\## Overview

This project sets up basic Kubernetes monitoring using Prometheus for metrics collection and Grafana for visualization. Grafana is configured to automatically use Prometheus as a datasource via provisioning.



\## Components

\### Prometheus

\- ConfigMap: Prometheus scrape configuration

\- Deployment: Prometheus server

\- Service: `prometheus-svc` (ClusterIP)



Location: `manifests/prometheus/`



\### Grafana

\- Deployment: Grafana UI

\- Service: `grafana-svc` (ClusterIP)

\- ConfigMap: Provisioned datasource pointing to Prometheus (`http://prometheus-svc:9090`)



Location: `manifests/grafana/`



\## Tools

Kubernetes, Prometheus, Grafana, YAML, Git/GitHub



\## How it Works

\- Prometheus runs on port 9090 and exposes metrics.

\- Grafana runs on port 3000 and loads Prometheus as the default datasource using a ConfigMap mount.



