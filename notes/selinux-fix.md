# SELinux & Permissions Tips

If Prometheus or Node Exporter fail to start:

1. Make binaries executable:
```bash
chmod +x /usr/local/bin/prometheus
chmod +x /usr/local/bin/node_exporter
Check SELinux:

sestatus
setenforce 0        # temporarily set permissive mode
