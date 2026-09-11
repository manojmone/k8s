# Dedicated CKA Preparation Plan

# Goal

Prepare for and pass the Certified Kubernetes Administrator (CKA) exam through a structured 8-week program focused on hands-on practice, troubleshooting, and exam readiness.

---

# Core Resources

## Official Certification
- CKA: https://www.cncf.io/training/certification/cka/

## Official Curriculum
- https://github.com/cncf/curriculum

## Training Courses

### Linux Foundation
- Kubernetes Fundamentals (LFS258)
- https://training.linuxfoundation.org/training/kubernetes-fundamentals-lfs258/

### KodeKloud CKA Course
- https://kodekloud.com/courses/certified-kubernetes-administrator-cka/

### Killer.sh Simulator
- https://killer.sh

---

# Lab Platforms

## KillerCoda
https://killercoda.com/kubernetes

Recommended Labs:
- Pods
- Deployments
- Services
- Storage
- RBAC
- Troubleshooting

## Play with Kubernetes
https://labs.play-with-k8s.com/

## KodeKloud Labs
https://kodekloud.com

---

# 8-Week Study Plan

## Weeks 1-2: Core Workloads

Topics:
- Pods
- ReplicaSets
- Deployments
- Namespaces
- Services

Goals:
- Create and manage workloads using kubectl
- Understand imperative vs declarative management

Labs:
- 20+ KillerCoda exercises
- Kubernetes official tutorials

---

## Weeks 3-4: Configuration and Storage

Topics:
- ConfigMaps
- Secrets
- Resource Quotas
- Limit Ranges
- Persistent Volumes
- Persistent Volume Claims
- Storage Classes

Goals:
- Deploy stateful workloads
- Troubleshoot storage issues

Labs:
- KodeKloud Storage Labs
- PVC and Stateful Application deployments

---

## Weeks 5-6: Networking and Security

Topics:
- ClusterIP
- NodePort
- LoadBalancer
- Ingress
- CoreDNS
- RBAC
- Service Accounts
- Network Policies

Goals:
- Secure cluster workloads
- Configure traffic routing

Labs:
- RBAC scenarios
- Ingress Controller installations
- Network policy exercises

---

## Week 7: Troubleshooting and Mock Exams

Topics:
- CrashLoopBackOff
- ImagePullBackOff
- Failed Scheduling
- DNS Failures
- Node NotReady

Activities:
- Killer.sh simulations
- Timed practice tests
- Documentation navigation drills

---

## Week 8: Final Exam Readiness

Daily Activities:
- 2-hour timed labs
- kubectl speed drills
- Review weak domains
- Full mock exam

Exam Goal:
- Complete all tasks confidently within time limits

---

# CKA Command Checklist

## Workloads

```bash
kubectl run
kubectl create deployment
kubectl scale deployment
kubectl rollout undo
kubectl expose
```

## Configuration

```bash
kubectl create configmap
kubectl create secret
kubectl edit
kubectl patch
```

## Networking

```bash
kubectl expose
kubectl get ingress
kubectl describe svc
```

## Storage

```bash
kubectl get pv
kubectl get pvc
kubectl describe pvc
```

## Security

```bash
kubectl create role
kubectl create rolebinding
kubectl auth can-i
```

---

# Exam-Day Strategy

1. Complete easy questions first.
2. Flag difficult scenarios and return later.
3. Use kubectl imperative commands whenever faster.
4. Verify every task before moving on.
5. Allocate final 15 minutes for validation.

---

# Success Metrics

Before booking the exam, ensure:

- 80%+ score on practice exams
- All curriculum domains covered
- Comfortable with documentation search
- Able to complete Killer.sh simulations within time limits
- Strong troubleshooting skills across workloads, networking, storage, and security

---

# Recommended Weekly Time Commitment

- Courses: 4 hours
- Labs: 8 hours
- Documentation: 2 hours
- Mock Exams: 2 hours

Total: 16 hours/week

Recommended ratio:
- 30% Theory
- 70% Hands-on Practice
