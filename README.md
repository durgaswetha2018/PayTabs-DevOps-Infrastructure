PayTabs – IT Administration, DevOps & Infrastructure

Project Overview

This project demonstrates Linux system administration, Nginx web hosting, monitoring, troubleshooting, Bash automation, and Docker deployment as part of the PayTabs Infrastructure Internship Assessment.

Technologies Used

- Linux (Ubuntu)
- Nginx
- Docker
- Prometheus
- Node Exporter
- Bash Scripting
- Git and GitHub

Key Implementations

1. Linux Administration

- Created administrative and application users.
- Configured password aging policies.
- Prepared SSH security configuration.
- Configured UFW firewall rules.

2. Nginx Web Hosting

- Installed and configured Nginx.
- Hosted a custom PayTabs webpage.
- Configured access and error logs.
- Tested HTTP responses.

3. Monitoring

- Installed Prometheus and Node Exporter.
- Configured system metrics collection.
- Verified monitoring targets were UP.

4. Troubleshooting

- Tested network connectivity.
- Inspected ports and running processes.
- Analysed Nginx logs.
- Tested HTTP 200 and 404 responses.

5. Health Check Automation

Created a Bash script at "/usr/local/bin/healthcheck.sh" to monitor:

- Hostname and uptime
- CPU load
- Memory and disk usage
- Top processes
- Nginx process status

Run:
"sudo /usr/local/bin/healthcheck.sh"

6. Docker Deployment

- Built a custom Nginx image: "paytabs-nginx:v1"
- Created a container: "paytabs-web"
- Mapped host port 8081 to container port 80.
- Verified the application using HTTP 200 OK.

Build:
"docker build -t paytabs-nginx:v1 ./docker"

Run:
"docker run -d --name paytabs-web -p 8081:80 --restart unless-stopped paytabs-nginx:v1"

Test:
"curl -I http://localhost:8081"

Project Structure

PayTabs-DevOps-Infrastructure/
├── docker/
│   ├── Dockerfile
│   └── index.html
├── docs/
│   ├── INFRASTRUCTURE.md
│   └── architecture.mmd
└── README.md

Documentation

- Detailed implementation: "docs/INFRASTRUCTURE.md"
- Architecture diagram: "docs/architecture.mmd"

Environment Limitations

This project was implemented in GitHub Codespaces, a managed container environment. SSH hardening and firewall rules were prepared but not fully activated or verified as production controls. Prometheus and Node Exporter targets were verified. Grafana was not configured, and rsyslog service operation was not verified.

Author

Durga M.
MSc Applied Data Science
SRM Institute of Science and Technology
