# Performance Testing – Apache JMeter

## 1. Overview

Performance testing evaluates an application's responsiveness, stability, scalability, and behaviour under different workloads.

This document covers performance testing concepts, test scenarios, Apache JMeter components, execution approach, and result analysis.

**Tool:** Apache JMeter  
**Testing Type:** Performance, Load, Stress, Spike, and Soak Testing

Note: The scenarios and configurations below are illustrative portfolio examples, not actual execution results from a live application.

## 2. Objectives

- Evaluate application response time under different workloads.
- Identify performance bottlenecks.
- Understand application behaviour under concurrent users.
- Validate application stability during extended usage.
- Monitor throughput, errors, and server response behaviour.

## 3. Types of Performance Testing

| Testing Type | Purpose |
|---|---|
| Load Testing | Checks application behaviour under expected user load. |
| Stress Testing | Evaluates behaviour beyond expected capacity. |
| Spike Testing | Checks response to sudden increases or decreases in traffic. |
| Soak Testing | Evaluates stability over an extended period. |
| Scalability Testing | Checks how performance changes as resources or users increase. |

## 4. Apache JMeter Overview

Apache JMeter is an open-source tool used to perform load and performance testing on applications and services.

It supports HTTP/HTTPS requests, API testing, assertions, parameterisation, and performance reporting.

### Important JMeter Components

| Component | Purpose |
|---|---|
| Test Plan | Main container for the complete test. |
| Thread Group | Defines virtual users and execution behaviour. |
| HTTP Request | Sends requests to application endpoints. |
| HTTP Header Manager | Adds request headers such as Content-Type and Authorization. |
| CSV Data Set Config | Reads test data from CSV files. |
| Assertions | Validates responses and expected behaviour. |
| Listeners | Display and collect test results. |
| Timer | Controls delays between requests. |
| Summary Report | Provides execution statistics. |
| Aggregate Report | Provides response-time and throughput metrics. |

## 5. Sample Performance Test Scenarios

| ID | Scenario | Expected Behaviour |
|---|---|---|
| PERF-001 | Single-user response validation | Application responds successfully. |
| PERF-002 | Normal load test | Application handles expected concurrent users. |
| PERF-003 | Increasing user load | Performance remains within defined thresholds. |
| PERF-004 | Stress test | System behaviour beyond expected capacity is observed. |
| PERF-005 | Spike test | Application handles sudden traffic increases gracefully. |
| PERF-006 | Soak test | Application remains stable during extended execution. |
| PERF-007 | API response validation | API returns valid responses under load. |
| PERF-008 | Error-rate monitoring | Unexpected failures remain within the agreed threshold. |

## 6. Sample JMeter Test Plan

**Illustrative scenario:** Employee Management API

Example endpoint: `GET /api/employees`

Sample configuration:

| Parameter | Example Value |
|---|---|
| Virtual Users | 50 |
| Ramp-up Period | 60 seconds |
| Loop Count | 5 |
| Request Method | GET |
| Protocol | HTTPS |
| Response Assertion | HTTP 200 |
| Content Type | application/json |

These values are example settings only. Actual load levels and acceptable response times must be agreed based on application requirements and environment capacity.

### Suggested Test Plan Structure

1. Test Plan
2. Thread Group
3. HTTP Request Defaults
4. HTTP Header Manager
5. HTTP Request
6. Response Assertion
7. Summary Report
8. Aggregate Report

## 7. Performance Metrics

| Metric | Description |
|---|---|
| Response Time | Time taken by the application to respond. |
| Throughput | Number of requests processed over a period. |
| Error Rate | Percentage of requests that fail. |
| Average Response Time | Average time taken across requests. |
| Median | Middle response-time value. |
| 90th Percentile | Response time within which 90% of requests complete. |
| 95th Percentile | Response time within which 95% of requests complete. |
| 99th Percentile | Response time within which 99% of requests complete. |
| Concurrent Users | Number of users executing requests simultaneously. |

## 8. Performance Testing Execution Approach

1. Understand application functionality and performance requirements.
2. Identify critical workflows and API endpoints.
3. Prepare test data and test environment.
4. Create a JMeter Test Plan.
5. Configure Thread Groups and HTTP Requests.
6. Add headers, authentication, and parameterisation where required.
7. Configure assertions to validate responses.
8. Execute tests with controlled user loads.
9. Monitor response time, throughput, and error rate.
10. Analyse reports and identify performance bottlenecks.
11. Document findings and share observations with the development team.

## 9. Result Analysis

During performance testing, the following should be reviewed:

- Response-time trends.
- Throughput under different workloads.
- Failed requests and error percentages.
- Performance degradation as concurrency increases.
- Unusual response-time spikes.
- Potential application or infrastructure bottlenecks.

Performance results should be compared against agreed acceptance criteria rather than arbitrary thresholds.

## 10. Best Practices

- Use realistic test data.
- Start with a small user load and increase gradually.
- Avoid running heavy load tests against production without explicit approval.
- Monitor server-side resources alongside JMeter results.
- Use CSV parameterisation for multiple test users.
- Add assertions to validate response correctness.
- Separate load, stress, spike, and soak test results.
- Save JMeter test plans and execution reports.
- Document environment, workload, and test configuration.

## 11. Portfolio Summary

This section demonstrates understanding of performance testing fundamentals and Apache JMeter concepts, including test planning, workload configuration, API performance scenarios, metrics, and result analysis.

**Execution Status:** Illustrative documentation. No live performance execution results are claimed.
