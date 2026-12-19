# Test Plan - Supplier RFQ Management System

## 1. Project Overview

This test plan describes the functional testing approach
for a Supplier Request for Quotation (RFQ) Management System
developed using the SoftExpert platform.

The system supports the purchasing process by allowing
users to create RFQs, submit quotation requests to suppliers,
receive commercial proposals, and extract cost breakdown
information for further analysis.

The purpose of this document is to define the testing
scope, objectives, approach, and expected deliverables.

This project is based on professional experience with
corporate systems and uses fictional data for
portfolio demonstration purposes.

---

## 2. Testing Objectives

The main objectives of the testing process are:

- Verify that RFQs can be created with the required information.
- Validate the RFQ submission process.
- Verify the receipt of supplier quotations.
- Validate the extraction of cost breakdown information.
- Ensure data consistency throughout the quotation process.
- Identify functional defects and unexpected system behavior.
- Verify that the system meets the defined business requirements.

---

## 3. Test Scope

### 3.1 In Scope

The following functionalities are included in the testing scope:

#### RFQ Creation

- Creation of new quotation requests.
- Validation of mandatory fields.
- Verification of entered information.
- Validation of RFQ registration.

#### RFQ Submission

- Submission of quotation requests to suppliers.
- Verification of supplier information.
- Validation of the submission process.

#### Supplier Quotations

- Receipt of supplier responses.
- Verification of quotation information.
- Validation of submitted commercial data.

#### Cost Breakdown Extraction

- Extraction of cost breakdown information.
- Verification of extracted values.
- Validation of data consistency.
- Identification of missing or incorrect information.

### 3.2 Out of Scope

The following activities are not included in
the initial testing scope:

- Performance and load testing.
- Security and penetration testing.
- Automated testing.
- Infrastructure testing.
- Integration testing with external systems.

These activities may be considered in future
versions of the project.

---

## 4. Testing Strategy

The testing process will focus on manual
functional testing and data validation.

### 4.1 Functional Testing

Verify that the system functionalities
behave according to the expected business rules.

### 4.2 Positive Testing

Validate system behavior when users provide
valid information and follow the expected workflows.

Examples:

- Creating an RFQ with valid information.
- Submitting an RFQ with the required data.
- Receiving a quotation containing valid cost information.

### 4.3 Negative Testing

Verify how the system handles invalid,
incomplete, or unexpected information.

Examples:

- Attempting to create an RFQ without mandatory fields.
- Submitting incomplete quotation information.
- Processing cost breakdown data with missing values.

### 4.4 Data Validation

Verify the accuracy and consistency of
information processed by the system.

Examples:

- Comparing submitted quotation values with extracted data.
- Checking cost breakdown components.
- Identifying inconsistencies between source and output data.

---

## 5. Test Environment

| Item | Description |
|------|-------------|
| Application | Supplier RFQ Management System |
| Platform | SoftExpert |
| Testing Type | Manual Functional Testing |
| Test Data | Fictional / Synthetic |
| Test Documentation | Markdown |
| Version Control | GitHub |
| Test Execution Environment | To be defined |

The actual corporate testing environment
is not reproduced in this repository.

---

## 6. Entry Criteria

Testing activities should begin when:

- The functionality to be tested is available.
- Business requirements are defined.
- Expected results are documented.
- Test cases are prepared.
- Required test data is available.

---

## 7. Exit Criteria

Testing activities may be considered complete when:

- All planned test cases have been executed.
- Test results have been documented.
- Identified defects have been recorded.
- Critical defects have been resolved or formally accepted.
- The final testing status has been documented.

---

## 8. Test Deliverables

The expected deliverables include:

- Test Plan
- Test Scenarios
- Test Cases
- Test Execution Records
- Bug Reports
- Test Evidence

---

## 9. Test Case Organization

Test cases will be organized according
to the main system functionalities.

| Test ID | Test Scenario | Priority |
|---------|---------------|----------|
| TC001 | RFQ Creation | High |
| TC002 | RFQ Submission | High |
| TC003 | Supplier Quotation Receipt | High |
| TC004 | Cost Breakdown Extraction | High |
| TC005 | Mandatory Field Validation | Medium |
| TC006 | Invalid Cost Breakdown Data | Medium |

The test cases will be documented individually
and updated as the project evolves.

---

## 10. Risks and Limitations

The main limitations of this portfolio project include:

- No access to the original corporate testing environment.
- Use of fictional data instead of real supplier information.
- Limited ability to reproduce actual system behavior.
- Test scenarios based on professional experience
  rather than direct access to the application.

These limitations will be considered when
documenting test execution results and evidence.

---

## 11. Confidentiality

This project is intended exclusively for
professional portfolio demonstration.

No confidential company information,
supplier data, internal documents,
or proprietary system configurations
will be disclosed.

All examples will use fictional or
anonymized information.
