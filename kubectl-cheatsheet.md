# kubectl cheatsheet

Read-only commands first. Anything that changes state is at the bottom, on purpose.

## What's running

```bash
kubectl get pods -n <ns> -o wide                 # where each pod runs
kubectl get pods -n <ns> --sort-by=.status.startTime
kubectl get pods -A | grep -v Running            # everything that is not healthy
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail -30
kubectl top pod -n <ns> --sort-by=memory         # needs metrics-server
```

## Why is this pod unhappy

```bash
kubectl describe pod <pod> -n <ns>               # events at the bottom are the useful part
kubectl logs <pod> -n <ns> --tail=200
kubectl logs <pod> -n <ns> --previous            # logs of the crashed container
kubectl logs <pod> -n <ns> -c <container> -f     # one container, follow
kubectl get pod <pod> -n <ns> -o jsonpath='{.status.containerStatuses[*].lastState}'
```

| Status | First thing to check |
|---|---|
| CrashLoopBackOff | `logs --previous`, exit code in `describe` (137 = killed, often OOM) |
| ImagePullBackOff | Image name and tag, registry secret, `describe` events |
| Pending | `describe` events: not enough CPU/memory, node selector, PVC not bound |
| OOMKilled | Memory limit vs real usage (`kubectl top`), heap settings |
| Running but not Ready | Readiness probe path and port, dependency not reachable |

## Deployments and rollouts

```bash
kubectl rollout status deploy/<name> -n <ns>
kubectl rollout history deploy/<name> -n <ns>
kubectl get deploy <name> -n <ns> -o jsonpath='{.spec.template.spec.containers[*].image}'
kubectl get rs -n <ns>                           # old and new ReplicaSets during a rollout
```

## Config and access

```bash
kubectl get cm,secret -n <ns>                    # names only; do not print secret values in shared terminals
kubectl auth can-i --list -n <ns>
kubectl config get-contexts
kubectl config current-context                   # check before every change
```

## Nodes

```bash
kubectl get nodes -o wide
kubectl describe node <node> | grep -A8 "Allocated resources"
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
```

## Changes (double-check the context first)

```bash
kubectl rollout restart deploy/<name> -n <ns>    # rolling restart
kubectl rollout undo deploy/<name> -n <ns>
kubectl scale deploy/<name> -n <ns> --replicas=<n>
kubectl delete pod <pod> -n <ns>                 # the controller recreates it
```

## Habits that save time

- Run `kubectl config current-context` before anything that changes state.
- During a rollout, watch it and do not delete pods by hand.
- Add `-o yaml` or `-o jsonpath` when `describe` is too noisy.
