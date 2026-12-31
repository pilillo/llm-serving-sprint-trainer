# Routing across replicas

**Why it matters:** with several replicas, where a request lands changes its speed.

## Why round-robin is weak
LLM requests differ enormously in cost, and each replica has its own KV cache. Equal request counts do not mean equal load.

## What a good router looks at
- queue length and running requests;
- KV cache usage;
- whether a replica already holds the request's **prefix**;
- which **LoRA adapters** a replica has loaded.

Prefix-aware routing and load balancing pull against each other: sending everyone to the cached replica overloads it. Routers weigh both.

## Gateway API Inference Extension
This official Kubernetes project turns a gateway into an **inference gateway**. An **Endpoint Picker** chooses the backend using metrics and capabilities from the model servers, such as prefix-cache status and LoRA availability. It also supports model-aware routing and serving priority.

## LoRA adapters
A **LoRA** adapter is a small set of extra weights on a shared base model. vLLM can serve several adapters on one base model, chosen per request.

## Exam traps
- Session stickiness alone does not balance load.
- A router needs fresh signals from the engines, not only HTTP status.
- Different adapters cannot reuse each other's cached prefix.

## Recap
- Route on load and cache, not turn order.
- Balance prefix reuse against hot spots.
- Inference gateways standardise this on Kubernetes.
