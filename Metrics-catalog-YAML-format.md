# YAML format

## General structure

The YAML file is composed of 7 key/value mappings:

Tag | Type | Description
----|------|------------
name | string | Always “Continuous Audit Metrics Catalog”
version | string | The current version of the metrics catalog.
url | string | A pointer to the official page describing the continuous audit metrics working group and catalog. Currently:https://cloudsecurityalliance.org/artifacts/the-continuous-audit-metrics-catalog/
ccm_version | string | The version of the CSA Cloud Controls Matrix (CCM) that this catalog references: each metric references one or more CCM controls.
copyright | string | A copyright notice from CSA.
metrics | collection | A collection of structures, each representing a metric, as detailed hereafter.
ccmReferences | collection | A collection of structures, each describing a CCM control referenced in a metric as a primary CCMv4 control, provided for documentation purpose.

The following example shows the first few lines of the YAML file, which illustrate this structure.

```yaml
---
name: Continuous Audit Metrics Catalog
version: 1.0.0
url: https://cloudsecurityalliance.org/artifacts/the-continuous-audit-metrics-catalog/
ccm_version: 4.0.5
copyright: (C) Cloud Security Alliance, 2022.
metrics:
- id: AIS-06-M1
  primaryControlId: AIS-06
  … (truncated)
```

## Metric YAML structure

Each metric in the catalog is a structure with the following key/value mappings:

Key | Type | Value
-- | -- | --
id | string | A unique identifier of the metric.Each metric is identified as: [primary control ID]-M[ordinal number of metric submitted for the control]. For example, the metric ID AIS-06-M1 represents the first metric submitted to the catalog for control AIS-06 in the CCM.
primaryControlId | string | A primary security control in the CSA CCMv4 that can be related to the defined metric. Implementing the corresponding metric provides measurements that support attestation of a cloud security control’s implementation and effectiveness for management and auditors.
relatedControlIds | collection | A list of strings representing all other CCMv4 controls that are related to the metric in addition to the primary control already described.A metric may be related to a control in at least two ways:The metric may provide assurance regarding the effectiveness of more than one CCMv4 control.The metric may rely on the assumption that other CCMv4 controls are in place as necessary conditions specified in the implementation guidelines.
metricsDescription | string | A one-sentence statement of the security attribute being measured.
expression | structure | A definition of the security attribute and its measurement method, which forms the core description of the metric. This is represented as a structure detailed below.
rules | Block string(markdown) | A list of rules that MUST be followed to perform a measurement and obtain measurement results with this metric.When the expression is a mathematical formula, the rules can be used to detail how different fields in the formula are calculated.
sloRecommendations | structure | Industry best-practice recommended objectives that organizations should meet, in terms of the measurement results obtained through the metrics (e.g., minimum expected level). This information represents a general recommendation—not a requirement—and it should be adapted to the organization’s risk profile.This is represented as a structure detailed below.
implementationGuidelines | Block string(markdown) | An optional set of guidelines and clarifications that may assist the reader in the interpretation and implementation of the proposed metric.
auditingGuidelines | Block string(markdown) | An optional set of guidelines that describe how to assess the implementation of the metric, from an auditing perspective.
samplingPeriod | string | The timespan of events included in the measurement (e.g. the last 30 days) in the ISO 8601 duration format.A sampling period is used to limit the scope of measurement to events that cover a specific period of time. Many metrics do not apply to events and, as a consequence, not all metrics may have a sampling period.

The following example shows a single metric, which illustrates this structure.

```yaml
- id: AIS-07-M3
  primaryControlId: AIS-07
  relatedControlIds:
  - AIS-02
  - AIS-06
  - TVM-07
  - DCS-06
  metricDescription: This metric measures the coverage for application vulnerability
    remediation across the production code.
  expression:
    formula: "(A/B)*100"
    parameters:
    - id: prod_apps_deployed_with_acceptable_vuls
      name: A
      description: Number of deployed production applications with acceptable level
        of risk from application security vulnerabilities
    - id: prod_apps_deployed
      name: B
      description: Total Number of deployed production applications
  rules: 'Production Application = Applications tracked within the software inventory
    established in CCMv4 DCS-06. Acceptable level of risk from application security
    vulnerabilities:  Vulnerabilities categorized as medium or low risk as well as
    critical or high vulnerabilities marked or identified as \''Accepted\'' (i.e.
    remediation not required).  Examples  of accepted vulnerabilities can be false
    positives or vulnerabilities with compensating controls that make the residual
    risk of exploitation acceptable.'
  sloRecommendations:
    sloRangeMin: 80%
  implementationGuidelines: There must be a Software Inventory of Deployed
    Production Code (see DCS-06 for more info). Production code must be quantified     
    based on the organization's definition of deployed code running in production 
    (e.g. microservices, builds, releases, packages, libraries, serverless 
    functions, etc.).  
    This should be the same number used to measure AIS-06. The definition of 
    deployed production application used for the software inventory should be 
    aligned with application security scanning, testing, and/or reporting methods 
    where possible to simplify measurement. 
    Acceptable Level of Risk should be defined by the organizations vulnerability
    management guidelines (e.g. only Critical and High vulnerabilities, or Medium
    Vulnerabilities and Higher, etc. Classification of vulnerabilities as High or
    Critical risk, etc. should be defined in the Vulnerability Management tool
    Based on industry-accepted scoring system such as Common Vulnerability Scoring
    System (CVSS) (https://nvd.nist.gov/vuln-metrics/cvss). For instance,     
    vulnerabilities with a CVSS score of 9 or higher are Critical, and
    vulnerabilities with CVSS scores between 7 and 9 could be defined as 
    High risk.)
  auditingGuidelines: Here are some auditing guidelines.
  samplingPeriod: P30D
```

## The expression YAML structure

Key | Type | Value
-- | -- | --
formula | string | A string describing the metric's measurement method as a mathematical expression, as commonly expressed in programming languages like javascript or C.Example: 100*A/B
parameters | collection | A collection of structures further describing the variables that are used in the formula.For example, if the formula is 100*A/B then the parameters A and B are defined individually as parameters.These structures are defined below.

## The parameter YAML structure

Key | Type | Value
----|------|------
id  |   |  
name |   |  
description |   |  

## The sloRecommendations YAML structure

Key | Type | Value
----|------|------
sloRangeMin | string |  

## The ccmReferences YAML collection

Key | Type | Value
----|------|------
id  |   |  
title |   |  
specification |   |  
