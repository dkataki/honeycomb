                    ┌────────────────────────────┐
                    │        Honeycomb.io         │
                    │   (Tracing + Observability) │
                    └──────────────┬──────────────┘
                                   ▲
                                   │ OTLP (gRPC/HTTP)
                   ┌───────────────┴────────────────┐
                   │      OpenTelemetry Collector    │
                   │      (Deployment / ClusterIP)   │
                   └───────────────┬────────────────┘
                                   ▲
                    OTLP Export    │
                                   │
                 ┌─────────────────┴──────────────────┐
                 │       OTel Agent DaemonSet         │
                 │ (runs on every node: sidecar-less) │
                 └─────────────────┬──────────────────┘
                                   ▲
                                   │ Auto-Instrumentation
            ┌──────────────────────┼────────────────────────┐
            │                      │                         │
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│   Namespace A         │ │   Namespace B         │ │   Namespace C         │
│   Many Pods           │ │   Many Pods           │ │   Many Pods           │
│ (App Containers)      │ │ (App Containers)      │ │ (App Containers)      │
└──────────────────────┘ └──────────────────────┘ └──────────────────────┘

