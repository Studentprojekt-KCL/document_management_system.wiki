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
|Privilege escalation|An unauthorized person gets access to the administrator panel.|   |   |
|Unauthorized file access|A user is able to access a file or some related data to which the individual should not have access.|   |   |
|DOS attack|   |   |   |

### Vulnerability monitoring and Scanning

### Risk response

### Privacy Impact

# Design

## Establish security requirements

## Analyze attack surface

## Threat modeling (STRIDE)

### Spoofing

### Tampering

### Reputation

### Information Disclosure

### Denial of service

### Elevation of Privilege

# Implementation

# Verification

# Release

# Response