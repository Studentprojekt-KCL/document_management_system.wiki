# Requirements
## Establishing security requirements
- Enforced access rules for connected systems
- HTTP version => 2.0
- Active access hardening
- Encrypted data in transit and in storage
- CSRF prevention
- Parameterized queries, and input sanitization (preventing SQL injections)
- Role based message structure (E.g. for LLM contexts)
- Execution of vulnerability scans
- Least privilege principle
- SBOM and ADRs for all used 3d party libraries

## Create quality gates

## Create Security & Privacy Risk Assessment (NIST 800-53)
### Security categorization
The system provides a visualization and caching layer for file attributes and content. While the authorization process shall rely on access defined outside the scope of this system, the usage of the optional cache, entails high impact for confidentiality in the case of a system breach. Meanwhile, the availability impact in case of a system failure has at most moderate impact considering all information exists in data sources. Furthermore, the integrity of data supplied to users is consistently high within the scope of this system, considering prevention mechanisms from altering base information.

### Risk Assessment
|Threat|Vulnerability|Likelihood|Impact|
|---|---|---|---|
|Privilege escalation|An unauthorized person gets access to the administrator panel.|2|5|
|Unauthorized file access|A user is able to access a file or some related data to which the individual should not have access.|2|4|
|DOS attack|The system not accessible due to externally denial of service attack.|3|2|

Likelihoods and Impacts are given as a value between 1 and 5, where 5 is the highest.

### Vulnerability monitoring and Scanning

### Risk response

### Privacy Impact

# Design

## Establish security requirements

## Analyze attack surface

## Threat modeling (STRIDE)
The threat modeling is based on the thread scope defied by the system below:
![Threat modeling](https://github.com/Studentprojekt-KCL/document_management_system/blob/develop/documentation/images/threat_modeling.png)


### Spoofing

|Threat description|Impact|Mitigation strategy|
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |

### Tampering

|Threat description|Impact|Mitigation strategy|
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |

### Reputation

|Threat description|Impact|Mitigation strategy|
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |

### Information Disclosure

|Threat description|Impact|Mitigation strategy|
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |

### Denial of service

|Threat description|Impact|Mitigation strategy|
|---|---|---|
|   |   |   |
|   |   |   |
|   |   |   |

### Elevation of Privilege

|Threat description|Impact|Mitigation strategy|
|---|---|---|
|Unauthorized user is able access administrator panel.|Compromise of entire system.|Strong password authentication policy, two factor authentication enforced for administrator panel access.|
|Elevated file access privileges.|User is able to execute file actions which should not be allowed.|The file access is primarily outsourced to external AD of choice (optimized for EntraID).|

# Implementation

# Verification

# Release

# Response