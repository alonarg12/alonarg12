# Alonso Arguedas Miranda

**Delivery Consultant, Integration · IBM Expert Labs**  
Costa Rica · [LinkedIn](https://www.linkedin.com/in/alonso-arguedas-miranda-1a081285/)

I help teams trace failures across API gateways, messaging systems and backend services. In more than 12 years in IT, including my move from IBM DataPower and API Connect support into consulting, I’ve learned to start with one question. **Which part of the request still works?**

My work spans IBM DataPower, API Connect, IBM MQ and OpenShift. I use logs, packet captures and configuration reviews to explain what failed and how to verify a fix.

## Selected personal projects

### [Web Health Checker](https://github.com/alonarg12/web-health-checker) · Python

A command-line tool that checks one URL or a list, reports HTTP status and time to response headers, and exports results to CSV. It keeps going when a URL fails. Five automated tests run through GitHub Actions using simulated network responses.

### Why static pages returned 200 while PHP returned 503 · Linux

In my home lab, Apache still served static files and MariaDB answered queries. Kernel and systemd logs showed that PHP-FPM had hit its 512 MiB memory limit. I reduced the worker cap from 50 to 5 and repeated the workload with 10 concurrent requests.

| 20 requests per run | Before | After |
|---|---:|---:|
| Failed requests | 19 | 0 |
| Elapsed time | 5.28 s | 25.55 s |

The faster run failed almost immediately. With fewer workers, requests waited their turn and all 20 completed. The right worker count depends on the workload and memory budget.

## Currently studying

I’m preparing for the Certified Kubernetes Administrator exam in 2027 on my personal PC. My next focus is diagnosing memory limits and failed workloads in Kubernetes.

[Connect with me on LinkedIn](https://www.linkedin.com/in/alonso-arguedas-miranda-1a081285/) to discuss API integration, Linux troubleshooting or automation projects.
