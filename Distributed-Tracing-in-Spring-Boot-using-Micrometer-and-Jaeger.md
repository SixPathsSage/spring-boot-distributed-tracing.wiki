# Distributed Tracing in Spring Boot using Micrometer and Jaeger
Distributed tracing is a method used to track and observe the flow of requests as they move across different services in a distributed system or microservices architecture. 
It helps developers and system operators understand the end-to-end path of requests, identify bottlenecks, and diagnose performance issues in complex environments.

# Key Concepts of Distributed Tracing
**Trace:** A trace represents the entire journey of a single request as it travels through multiple services. It consists of multiple "spans" that represent each segment of the journey.

**Span:** A span is a single unit of work within a trace. For example, a span could represent a database query, an API call, or a task in a microservice. 

Each span has:
   - A start and end timestamp to measure the duration.
   - Context information, such as the service or function name.
     
**Context Propagation:** In distributed tracing, context propagation refers to the mechanism of carrying the trace and span identifiers across service boundaries. 
This ensures that as a request flows through different services, its trace ID and span information is maintained, allowing for proper tracking across the system.

## What is Observability?
Observability is the ability to get insights into the internal state of a system by observing its external outputs. Observability helps teams understand how a system is behaving, to detect, investigate, and remediate the issues that happen in the system.

![Pillars of Observability drawio](https://github.com/user-attachments/assets/6d84ede2-86e0-4670-9203-fb378244d496)


## OpenTelemetry
OpenTelemetry is an observability framework for cloud-native applications. OpenTelemetry provides a collection of APIs, SDKs, and tools to instrument, generate, collect, and export telemetry data (metrics, logs, and traces) 
to help you analyze your software’s performance and behaviour. The main reason to use OpenTelemetry is that it offers an open-source standard for implementing distributed telemetry

## Scope of this Session
In this session, we are going to focus only on tracing using
   - **Micrometer** to generate and propagate trace and spans (Instead of OpenTelemetry SDK or Agent for the sake of simplicity)
   - **OpenTelemetry Exporter** to export the Traces from Spring Boot Application to Jaeger.
   - **Jaeger** to store and visualize the data

## Architecture
    
![Architecture](https://github.com/user-attachments/assets/3368260a-35af-4559-9eb8-170982ea6da9)

### References
1. Source Code:  https://github.com/SixPathsSage/spring-boot-distributed-tracing
2. Observability with Spring Boot 3: https://spring.io/blog/2022/10/12/observability-with-spring-boot-3
3. Micrometer: https://docs.micrometer.io/micrometer/reference/implementations/otlp.html
4. OpenTelemetry Introduction: https://dev.to/sixpathssage/getting-started-with-opentelemetry-4kc1
5. Jaeger Docs: https://www.jaegertracing.io/docs/1.62/
