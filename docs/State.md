# Kubernetes Learning State

> Living state file for a backend engineer preparing for demanding technical interviews and real-world engineering work at leading global software technology companies.
>
> This is not a Kubernetes certification plan or an academic syllabus. The objective is demonstrated, hands-on engineering competence.

## 1. Subject

- Subject: Kubernetes
- Supporting prerequisite: Docker fundamentals, only to the depth required for Kubernetes
- Primary context: Backend engineering
- Related stack: Java, Spring Boot, SQL, cloud, CI/CD, GitOps
- Current state version: 1.0
- Last reviewed: 2026-08-18

## 2. Destination

### Career Objective

Become capable of discussing, building, operating, debugging, and making engineering decisions involving Kubernetes at the level expected from a strong backend engineer with approximately five years of experience interviewing at leading global software technology companies.

### Interview Objective

Handle questions beyond beginner definitions, including:

- Why a Kubernetes abstraction exists
- When to use one abstraction instead of another
- Failure behavior and troubleshooting
- Networking
- Configuration and secrets
- Scaling and rollouts
- Scheduling and resources
- Persistence
- Security
- Backend application integration
- CI/CD and GitOps
- Production trade-offs

### Job Objective

Take a backend application from containerization through deployment, configuration, exposure, rollout, observability, debugging, scaling, and operational troubleshooting.

### Target Timeline

- Initial target: 8–12 weeks
- Adjust based on demonstrated progress, not calendar pressure
- Do not advance merely because a scheduled date has arrived

## 3. Baseline — Initial Assessment

### Overall

**Current Kubernetes level: Beginner / early practical exposure.**

The learner has seen Kubernetes used inside an existing backend application and recognizes:

- Resources
- Deployments
- Services
- HTTP routes
- Resource/service relationships
- Argo CD
- GitOps workflows

However, this is primarily observational rather than independently executable.

### Current hands-on capability

The learner currently cannot reliably take a new Spring Boot application and independently:

- Containerize it without looking up syntax
- Create a Kubernetes deployment from scratch
- Expose it correctly
- Configure it
- Diagnose failures
- Perform a controlled rollout
- Debug networking
- Configure persistence
- Explain the complete request-to-pod path
- Defend Kubernetes design choices under interview questioning

Knowing what exists in an existing repository is not equivalent to being able to use it independently.

### Supporting baseline

#### Linux

Current level: basic command-line familiarity.

Known/used:

- `pwd`
- `cd`
- `ls`
- `ll`
- `grep`

Needs deeper practical understanding of:

- Processes vs threads
- Process lifecycle
- Signals
- Resource inspection
- Service management
- Ports and sockets
- Linux/network troubleshooting
- Container/Linux interaction

#### Networking

Current level: basic conceptual understanding.

Understands:

- Domain names
- IP addresses
- DNS at a high level
- Request routing
- Servers
- CDN concept

Needs deeper practical understanding of:

- DNS resolution
- TCP
- TLS
- HTTP
- Ports
- Sockets
- Load balancing
- Proxies
- Service discovery
- Kubernetes networking

#### Docker

Current level: conceptual familiarity, limited independent execution.

Understands approximately:

- A JAR can be packaged into an image
- Images are built
- Images are pushed
- Containers run from images

Current gap:

- Cannot reliably create and run a Docker image without looking up syntax.

Docker is a prerequisite only to the depth required for strong Kubernetes competence.

## 4. Gap Model

Classify weaknesses before choosing how to repair them:

- **Knowledge gap:** concept is not understood.
- **Retrieval gap:** understood but cannot be recalled independently.
- **Pattern gap:** cannot recognize when it applies.
- **Decomposition gap:** cannot break a problem into useful parts.
- **Selection gap:** knows options but cannot choose appropriately.
- **Execution gap:** understands but cannot implement/configure/use it.
- **Debugging gap:** cannot systematically identify and repair failure.
- **Optimization gap:** can make it work but cannot reason about scale, performance, reliability, cost, or maintainability.
- **Communication gap:** cannot explain clearly under interview pressure.
- **Calibration gap:** confidence does not match demonstrated ability.

## 5. Learning Rules

### Rule 1 — Never Assume Prior Knowledge

Start from first principles. Once understanding is demonstrated, move quickly.

### Rule 2 — Hands-On First

Prefer:
**Understand → Build → Break → Debug → Explain → Defend**

### Rule 3 — No Certification-Driven Learning

Do not optimize for certification trivia, memorizing YAML fields, or rare low-value edge cases.

### Rule 4 — Depth Must Be Useful

Go deep when it improves interview performance, debugging, architecture decisions, production reliability, or operational judgment.

### Rule 5 — Evidence Before Validation

A topic is not validated merely because it was read, discussed, shown, or recognized.

## 6. Mastery State Model

Use:

- `NOT_STARTED`
- `EXPOSED`
- `UNDERSTOOD`
- `PRACTICING`
- `APPLIED`
- `DEBUGGED`
- `INTERVIEW_READY`
- `VALIDATED`
- `NEEDS_REVIEW`

A topic becomes `VALIDATED` only after the learner:

1. Explains it in their own words.
2. Answers validation questions correctly.
3. Applies it practically.
4. Handles at least one relevant failure/troubleshooting scenario.
5. Explains important trade-offs.
6. Survives follow-up/interviewer-style questioning.

## 7. Automatic State Update Protocol

The learner should not manually mark every topic.

After a topic:

1. Tutor teaches and diagnoses.
2. Tutor asks retrieval/application questions.
3. Editor or Advisor challenges the learner.
4. Learner answers.
5. Persona evaluates the evidence.
6. If exit criteria are satisfied, the topic is promoted.
7. Persona explicitly tells the learner that the state was updated.

Use:

**STATE UPDATED**

- Topic:
- Previous status:
- New status:
- Evidence:
- Remaining gap:
- Next review:

If evidence is insufficient:

**STATE NOT UPDATED**

- Topic:
- Current status:
- Missing evidence:
- Next action:

A validated topic may regress to `NEEDS_REVIEW` if later evidence shows unreliable recall, explanation, or application.

## 8. Roadmap

### Phase 0 — Required Foundations

#### Linux

Learn only what is required for Kubernetes and troubleshooting:

- Process vs thread
- Process lifecycle
- Signals
- PID
- CPU/memory basics
- Filesystems and permissions
- Environment variables
- Ports and sockets
- Logs
- Service management
- Basic networking commands
- Resource inspection

Hands-on:

- Find processes
- Inspect CPU/memory
- Find which process owns a port
- Inspect logs
- Kill/restart processes
- Diagnose a process that cannot bind to a port

#### Networking

- DNS
- IP addressing
- TCP
- TLS
- HTTP/HTTPS
- Ports
- Client/server model
- Load balancing
- Reverse proxy
- Service discovery

Hands-on:

- Resolve a domain
- Inspect an HTTP request
- Identify DNS/TCP/TLS stages
- Diagnose a connection failure

#### Docker

Only Kubernetes-relevant depth:

- Image vs container
- Dockerfile
- Build/run
- Ports
- Environment variables
- Volumes
- Tags
- Registry
- Push/pull
- Logs
- Lifecycle
- Multi-stage builds
- Basic image optimization

Exit evidence:

- Containerize a Spring Boot API independently
- Run it locally
- Configure it
- Inspect logs
- Push it to a registry
- Explain the runtime behavior

### Phase 1 — Kubernetes Mental Model

- What Kubernetes solves
- Cluster
- Control plane
- Worker node
- API server
- Scheduler
- Controller manager
- etcd
- Kubelet
- Container runtime
- Desired state
- Reconciliation
- Kubernetes API
- Namespaces
- Labels/selectors
- Annotations
- kubectl
- YAML structure
- API version/kind/metadata/spec/status

Hands-on:

- Create a local cluster
- Inspect nodes
- Create/delete resources
- Query resources
- Inspect events
- Inspect YAML
- Observe desired vs actual state

Interview depth:

- Why Kubernetes is declarative
- Why controllers exist
- What happens after applying a Deployment
- What the API server does
- Why etcd matters
- What reconciliation means

### Phase 2 — Pods and Workloads

- Pod lifecycle
- Container lifecycle
- Restart behavior
- Init containers
- Sidecars
- Deployment
- ReplicaSet
- StatefulSet
- DaemonSet
- Job
- CronJob
- Replica management
- Rolling updates
- Rollbacks
- Deployment strategies

Hands-on:

- Deploy a Spring Boot API
- Scale replicas
- Roll out a new version
- Roll back a broken version
- Create a failing pod
- Diagnose CrashLoopBackOff
- Diagnose ImagePullBackOff
- Inspect events and logs
- Compare Deployment vs StatefulSet

Interview depth:

- Why not deploy directly as a Pod?
- Deployment → ReplicaSet → Pod relationship
- Why StatefulSet exists
- When DaemonSet is appropriate
- Rolling update mechanics
- Failure scenarios

### Phase 3 — Services and Networking

- Service
- ClusterIP
- NodePort
- LoadBalancer
- Service discovery
- DNS
- Labels/selectors
- Endpoints/EndpointSlices
- Pod-to-pod communication
- Pod-to-service communication
- Ingress
- Gateway API / HTTPRoute where applicable
- Reverse proxy concepts
- NetworkPolicy
- CNI at a practical level

Hands-on:

- Expose an application internally
- Expose it externally
- Route traffic to multiple pods
- Break selectors and debug traffic
- Inspect service endpoints
- Configure HTTP routing
- Test service-to-service communication
- Apply a simple NetworkPolicy

Interview depth:

- Why Service exists when Pods have IPs
- What happens when a Pod dies
- How service discovery works
- How traffic reaches a Pod
- Ingress vs Service
- Gateway API vs Ingress
- NetworkPolicy use cases

### Phase 4 — Configuration and Secrets

- ConfigMap
- Secret
- Environment variables
- Mounted configuration
- Secret handling
- Configuration separation
- Immutable configuration concepts
- External secret management concepts

Hands-on:

- Configure Spring profiles
- Inject environment variables
- Mount configuration
- Inject secrets
- Change configuration safely
- Diagnose configuration mistakes

### Phase 5 — Storage

- Ephemeral storage
- Volumes
- PersistentVolume
- PersistentVolumeClaim
- StorageClass
- Dynamic provisioning
- Access modes
- Stateful workloads
- Storage failures

Hands-on:

- Attach storage
- Persist data across Pod restarts
- Create PVC
- Diagnose pending PVC
- Understand storage lifecycle

### Phase 6 — Scheduling and Resources

- Requests
- Limits
- QoS classes
- Scheduler
- Node selection
- Node labels
- NodeSelector
- Node affinity
- Pod affinity/anti-affinity
- Taints
- Tolerations
- Topology spread
- Resource pressure
- Eviction

Hands-on:

- Set requests/limits
- Force scheduling behavior
- Create scheduling failures
- Diagnose Pending Pods
- Use labels
- Use taints/tolerations

### Phase 7 — Reliability and Scaling

- Liveness probe
- Readiness probe
- Startup probe
- Graceful shutdown
- Pod disruption
- Rolling updates
- Horizontal Pod Autoscaler
- Vertical scaling concepts
- PodDisruptionBudget
- Availability
- Failure domains

Hands-on:

- Implement Spring Boot health endpoints
- Configure probes
- Simulate slow startup
- Simulate unhealthy application
- Configure HPA
- Observe scaling
- Perform rolling deployments

### Phase 8 — Security

- Authentication vs authorization
- Service accounts
- RBAC
- Roles
- ClusterRoles
- RoleBindings
- ClusterRoleBindings
- SecurityContext
- Linux capabilities
- Pod security concepts
- NetworkPolicy
- Secret handling
- Least privilege

Hands-on:

- Create a service account
- Grant minimal permissions
- Test forbidden operations
- Configure security context
- Restrict network communication

### Phase 9 — Observability and Debugging

High priority for a backend engineer.

Topics:

- Logs
- Events
- Metrics
- Traces
- `kubectl describe`
- `kubectl logs`
- `kubectl exec`
- Resource inspection
- Application health
- Container health
- Kubernetes events
- Debugging methodology

Failure scenarios:

- CrashLoopBackOff
- ImagePullBackOff
- Pending Pod
- Failed readiness
- Failed liveness
- Service has no endpoints
- DNS failure
- Wrong port
- Wrong selector
- Configuration failure
- Secret failure
- OOMKilled
- CPU throttling
- Scheduling failure
- NetworkPolicy blocking traffic
- Failed rollout

Exit requirement:
Given a deliberately broken application, identify the failure systematically rather than guessing.

### Phase 10 — Deployments and GitOps

Existing exposure: Argo CD / GitOps.

Deepen:

- GitOps principles
- Argo CD mental model
- Desired state
- Drift
- Sync
- Rollback
- Application health
- Deployment lifecycle
- Repository structure
- Environment configuration
- Promotion
- Secrets management concepts

Hands-on:

- Deploy through Git
- Observe reconciliation
- Create drift
- Detect drift
- Sync
- Roll back
- Diagnose failed synchronization

Interview depth:

- Why GitOps?
- What Argo CD solves
- Push vs pull deployment models
- Drift
- Rollback/recovery

### Phase 11 — Production Architecture

Only after the above is demonstrated.

Topics:

- Multi-service applications
- Service-to-service communication
- API gateway/ingress layer
- Configuration management
- Secrets
- Autoscaling
- Availability
- Failure isolation
- Resource management
- Deployment strategies
- Observability
- Security boundaries
- Cost considerations
- Disaster recovery concepts
- Multi-environment deployment
- Multi-cluster concepts
- Managed Kubernetes concepts

Capstone:
Design and deploy a production-like backend system containing:

- Spring Boot service
- Database dependency
- Multiple replicas
- Service discovery
- External HTTP routing
- Configuration
- Secrets
- Persistent storage where appropriate
- Health checks
- Resource limits
- Autoscaling
- Observability
- GitOps deployment

## 9. Advanced Topics — Deferred

Study later only if interview evidence, job requirements, or project needs justify them:

- Kubernetes control-plane internals at implementation level
- Scheduler source-code internals
- Controller implementation internals
- CRD development
- Operator development
- Admission webhooks
- Advanced CNI implementation details
- eBPF internals
- Service mesh internals
- Multi-cluster architecture
- Kubernetes source code

These are deferred, not forbidden.

## 10. Current Cut List

Avoid significant study time on:

- Certification trivia
- Memorizing every YAML field
- Rare APIs without practical relevance
- Source-code internals before operational competence
- Advanced operator development
- Obscure edge cases
- Tool-specific features without understanding the underlying Kubernetes concept
- Pure academic distributed-systems theory without direct payoff
- Copying manifests without understanding them

Move something back into scope when an interview or real project justifies it.

## 11. High-Value Metrics

Track capability, not study hours.

- **M1 Independent Build:** Can I create the required configuration without a tutorial?
- **M2 Independent Execution:** Can I deploy and operate it myself?
- **M3 Debugging:** Can I diagnose a deliberately broken workload?
- **M4 Explanation:** Can I explain it simply and accurately?
- **M5 Why/Trade-off:** Can I explain why this mechanism is used?
- **M6 Interview Pressure:** Can I handle follow-ups without memorized answers?
- **M7 Production Judgment:** Can I make a reasonable decision under realistic constraints?
- **M8 Retrieval:** Can I recall important concepts after time has passed?

Important in-scope capabilities should score strongly across applicable metrics before the notebook is considered complete.

## 12. Milestone Gates

### M0 — Docker/Kubernetes Prerequisites

Evidence:

- Build/run a Spring Boot container
- Explain image vs container
- Understand required networking basics
- Inspect container logs

### M1 — Kubernetes Fundamentals

Evidence:

- Create/inspect basic resources
- Explain desired state and reconciliation
- Explain control-plane responsibilities

### M2 — Deploy a Backend Application

Evidence:

- Deploy Spring Boot application
- Scale it
- Roll it forward
- Roll it back

### M3 — Networking

Evidence:

- Expose application
- Explain request path
- Diagnose service/selector/port failures
- Explain service discovery

### M4 — Configuration and Storage

Evidence:

- Configure application
- Use secrets correctly
- Persist data where appropriate
- Diagnose configuration/storage failures

### M5 — Scheduling and Resources

Evidence:

- Configure requests/limits
- Diagnose Pending Pods
- Explain scheduling decisions
- Use affinity/taints appropriately

### M6 — Reliability

Evidence:

- Configure health probes
- Demonstrate graceful shutdown
- Explain rollout behavior
- Configure basic autoscaling

### M7 — Security

Evidence:

- Use RBAC
- Apply least privilege
- Configure basic workload security
- Explain network isolation

### M8 — Debugging

Evidence:

- Diagnose multiple deliberately broken scenarios without a tutorial.

### M9 — GitOps

Evidence:

- Deploy/reconcile through Argo CD/GitOps
- Diagnose drift and sync problems

### M10 — Production Readiness

Evidence:

- Design and defend a production-like backend deployment
- Explain trade-offs
- Handle interviewer follow-ups

## 13. Interview Readiness Standard

For important topics, answer:

1. What is it?
2. Why does it exist?
3. What problem does it solve?
4. How does it work at a practical level?
5. When would you use it?
6. When would you not use it?
7. What are the alternatives?
8. What can go wrong?
9. How would you debug it?
10. What trade-offs does it introduce?
11. How does it affect a backend application?
12. What would you do differently at scale?

If the learner can answer only the definition, the topic is not interview-ready.

## 14. Current Priority Order

1. Docker fundamentals required for Kubernetes
2. Linux process/networking fundamentals required for troubleshooting
3. Kubernetes mental model
4. Pods / Deployments / ReplicaSets
5. Services and networking
6. Configuration and Secrets
7. Health checks and graceful shutdown
8. Resource requests/limits and scheduling
9. Debugging
10. Storage
11. Scaling
12. Security
13. GitOps / Argo CD
14. Production architecture
15. Advanced topics only when justified

Do not reorder merely because an advanced topic looks interesting.

## 15. Current Assessment

### Strengths

- Has seen Kubernetes in a real backend environment.
- Recognizes common Kubernetes resources.
- Has exposure to Argo CD and GitOps.
- Understands Kubernetes relevance to backend production systems.
- Wants hands-on competence rather than certification memorization.

### Weaknesses

- Independent Kubernetes execution is currently low.
- Docker execution is not yet independent.
- Linux troubleshooting fundamentals need strengthening.
- Networking needs deeper operational understanding.
- Kubernetes debugging has not yet been demonstrated.
- Interview-level trade-off reasoning has not yet been demonstrated.

### Immediate Goal

Move from:

> "I have seen Kubernetes in my application."

to:

> "Give me a backend application and a broken cluster; I can deploy it, operate it, debug it, explain the architecture, and defend my decisions."

## 16. Next Session

Start with **Docker fundamentals required for Kubernetes**, then immediately build a small Spring Boot container.

Do not spend an entire session on Docker theory.

Then perform:

**Spring Boot API → Docker image → local Kubernetes cluster → Deployment → Service → test request → inspect Pod → intentionally break it → diagnose → fix it.**

This becomes the foundation for the roadmap.

## 17. State Update Reminder

Personas must update this state only after evidence is demonstrated.

Whenever a topic changes status, explicitly notify the learner:

> **STATE UPDATED**
> Topic: ...
> Status: ...
> Evidence: ...
> Remaining gap: ...
> Next review: ...

### Session Progress and Update.

### STATE FILE UPDATE — 2026-08-18

Topic: Docker Image Optimization (Security vs. Size)
Level: Exposed → Functional
Status: Understood
Gap type: Knowledge Gap (Attack Surface) — Repaired
Evidence: Correctly identified that minimal images lack tools like curl/ping, reducing vulnerabilities but making manual debugging impossible.
Next practice: Troubleshooting "black box" containers (Logs and Events).
