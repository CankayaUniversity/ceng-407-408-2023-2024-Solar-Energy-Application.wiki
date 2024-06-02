# ÇANKAYA UNIVERSITY

## FACULTY OF ENGINEERING

### COMPUTER ENGINEERING DEPARTMENT

**Test Plan, Test Design Specifications and Test Cases**

**Version 1**

CENG 408

Innovative System Design and Development II

**SOLAR ENERGY APPLICATION**

Erhan Özalp 201911047

Yunus Emre Görgü 201911202

Yunus Emre Arslan 202011075

Berkay Avcı 201811006

Advisor: Serdar Arslan

---

## Table of Contents

- [INTRODUCTION](#introduction)
  - [Version Control](#version-control)
  - [Overview](#overview)
  - [Scope](#scope)
  - [Terminology](#terminology)
- [FEATURES TO BE TESTED](#features-to-be-tested)
  - [Login (LG)](#login-lg)
  - [Sign Up (SU)](#sign-up-su)
  - [Add Customer (AC)](#add-customer-ac)
  - [Edit Customer (EC)](#edit-customer-ec)
  - [View Project (VP)](#view-project-vp)
  - [Add Project (AP)](#add-project-ap)
- [FEATURES NOT TO BE TESTED](#features-not-to-be-tested)
- [ITEM PASS/FAIL CRITERIA](#item-passfail-criteria)
  - [Exit Criteria](#exit-criteria)
- [REFERENCES](#references)
- [TEST DESIGN SPECIFICATIONS](#test-design-specifications)
  - [Login (LG)](#login-lg-1)
    - [Subfeatures to be tested](#subfeatures-to-be-tested)
    - [Test Cases](#test-cases)
  - [Sign Up (SU)](#sign-up-su-1)
    - [Subfeatures to be tested](#subfeatures-to-be-tested-1)
    - [Test Cases](#test-cases-1)
  - [Add Customer (AC)](#add-customer-ac-1)
    - [Subfeatures to be tested](#subfeatures-to-be-tested-2)
    - [Test Cases](#test-cases-2)
  - [Edit Customer (EC)](#edit-customer-ec-1)
    - [Subfeatures to be tested](#subfeatures-to-be-tested-3)
    - [Test Cases](#test-cases-3)
  - [View Project (VP)](#view-project-vp-1)
    - [Subfeatures to be tested](#subfeatures-to-be-tested-4)
    - [Test Cases](#test-cases-4)
  - [Add Project (AP)](#add-project-ap-1)
    - [Subfeatures to be tested](#subfeatures-to-be-tested-5)
    - [Test Cases](#test-cases-5)
- [DETAILED TEST CASES](#detailed-test-cases)
  - [LG.AD.01](#lgad01)
  - [LG.AD.02](#lgad02)
  - [LG.GT.01](#lggt01)
  - [LG.GT.02](#lggt02)
  - [SU.UR.01](#suur01)
  - [SU.UR.02](#suur02)
  - [AC.NC.01](#acnc01)
  - [AC.NC.02](#acnc02)
  - [EC.CI.01](#ecci01)
  - [EC.CI.02](#ecci02)
  - [VP.PV.01](#vppv01)
  - [AP.PC.01](#appc01)
  - [AP.PC.02](#appc02)

---

## INTRODUCTION

### 1.1 Version Control

| Version No | Description of Changes | Date |
|------------|------------------------|------|
| 1.0        | First Version          | Mar 22, 2024 |

### 1.2 Overview

The use case of solar panel simulation will be tested.

### 1.3 Scope

This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.

### 1.4 Terminology

| Acronym | Definition                          |
|---------|-------------------------------------|
| GUI     | Graphical User Interface            |
| ML      | Machine Learning                    |
| SP      | Solar Panel                         |

---

## FEATURES TO BE TESTED

This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

### 2.1 Login (LG)

This feature allows users to log in to the application using their email and password. Different user roles (e.g., admin, guest) may have different access levels and functionalities.

### 2.2 Sign Up (SU)

This feature allows new users to register for the application by providing their personal and company information.

### 2.3 Add Customer (AC)

This feature allows admin users to add new customers to the system by providing their details and address information.

### 2.4 Edit Customer (EC)

This feature allows admin users to edit existing customer information, including their details and address.

### 2.5 View Project (VP)

This feature allows users to view a list of existing projects, including project details, power output, address, owner, and last edited date.

### 2.6 Add Project (AP)

This feature allows admin users to create new projects by providing project details, net parameters, and location information.

---

## FEATURES NOT TO BE TESTED

- List Advanced simulation features (e.g., complex roof shapes, shading analysis)
- Integration with external data sources
- Reporting and analytics functionalities

These features are considered out of scope for this test plan due to time and resource constraints.

---

## ITEM PASS/FAIL CRITERIA

A test case is considered passed if the actual result matches the expected result. If the actual result deviates from the expected result, the test case is considered failed.

### 4.1 Exit Criteria

Testing of the product is considered successful when:
- 100% of the test cases are executed
- 95% of the test cases passed
- All High and Medium Priority test cases passed

---

## REFERENCES

1. [Çevrimiçi](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Solar-Energy-Application/wiki/Software-Requirements-Specification).

---

## TEST DESIGN SPECIFICATIONS

### 6.1 Login (LG)

#### 6.1.1 Subfeatures to be tested

- **Admin (LG.AD)**: Admin users can log in to the application using their credentials to access administrative features.
- **Company User (LG.GT)**: Company Users can log in to the application with limited access compared to admin users.

#### 6.1.2 Test Cases

| TC ID    | Requirements | Priority | Scenario Description                                        |
|----------|--------------|----------|-------------------------------------------------------------|
| LG.AD.xx | 3.1          | High     | Enter a valid admin user id and password                    |
| LG.AD.01 | 3.1          | High     | Enter a valid admin user id and blank password              |
| LG.GT.01 | 3.2          | Medium   | Enter a valid company user ID and password.                 |
| LG.GT.02 | 3.2          | Medium   | Enter a valid company user ID and a blank password.         |

### 6.2 Sign Up (SU)

#### 6.2.1 Subfeatures to be tested

- **User Registration (SU.UR)**: Allows new users to create an account by providing personal and security information.

#### 6.2.2 Test Cases

| TC ID    | Requirements | Priority | Scenario Description                                          |
|----------|--------------|----------|---------------------------------------------------------------|
| SU.UR.01 | 3.1          | High     | Successfully register with all required fields filled.         |
| SU.UR.02 | 3.1          | High     | Attempt to register with one or more required fields missing  |

### 6.3 Add Customer (AC)

#### 6.3.1 Subfeatures to be tested

- **Adding New Customer (AC.NC)**: Admin users can add new customer profiles to the system.

#### 6.3.2 Test Cases

| TC ID    | Requirements | Priority | Scenario Description                                          |
|----------|--------------|----------|---------------------------------------------------------------|
| AC.NC.01 | 3.2          | Medium   | Successfully add a new customer with all required fields filled. |
| AC.NC.02 | 3.2          | Medium   | Attempt to add a new customer with missing required fields.     |

### 6.4 Edit Customer (EC)

#### 6.4.1 Subfeatures to be tested

- **Editing Customer Information (EC.CI)**: Admin users can edit existing customer profiles.

#### 6.4.2 Test Cases

| TC ID    | Requirements | Priority | Scenario Description                                               |
|----------|--------------|----------|--------------------------------------------------------------------|
| EC.CI.01 | 3.2          | Medium   | Successfully update a customer's information with all required fields provided. |
| EC.CI.02 | 3.3          | Low      | Attempt to update a customer's information with one or more required fields missing. |

### 6.5 View Project (VP)

#### 6.5.1 Subfeatures to be tested

- **Project Viewing (VP.PV)**: Users can view details of existing projects including specifics like power output and ownership.

#### 6.5.2 Test Cases

| TC ID    | Requirements | Priority | Scenario Description                                            |
|----------|--------------|----------|-----------------------------------------------------------------|
| VP.PV.01 | 3.2          | Medium   | Successfully view a list of projects and their details.         |

### 6.6 Add Project (AP)

#### 6.6.1 Subfeatures to be tested

- **Project Creation (AP.PC)**: Admin users can create new projects with detailed parameters and location information.

#### 6.6.2 Test Cases

| TC ID    | Requirements | Priority | Scenario Description                                                |
|----------|--------------|----------|---------------------------------------------------------------------|
| AP.PC.01 | 3.2          | Medium   | Successfully create a new project with all necessary details provided. |
| AP.PC.02 | 3.3          | Low      | Attempt to create a new project with one or more required details missing. |

---

## DETAILED TEST CASES

### 7.1 LG.AD.01

**TC_ID**: LG.AD.01

**Purpose**: Enter a valid admin user id and password

**Requirements**: 3.1

**Priority**: High

**Estimated Time Needed**: 5 Minutes

**Dependency**: Add User test cases should pass

**Setup**: An admin user should be created.

**Procedure**:
1. Go to login page.
2. Enter a valid admin user id.
3. Enter the valid password for this user.
4. Click on the “Login” button.
5. Observe that the login is successful and the admin page appears.

**Cleanup**: Logout

### 7.2 LG.AD.02

**TC_ID**: LG.AD.02

**Purpose**: To verify that an admin cannot log in by entering a valid user ID but leaving the password field blank.

**Requirements**: 3.1

**Priority**: High

**Estimated Time Needed**: 5 Minutes

**Dependency**: None

**Setup**: Admin user ID must exist in the system.

**Procedure**:
1. Go to login page.
2. Enter a valid admin user id.
3. Leave the password field blank.
4. Click on the “Login” button.
5. Verify that the login attempt is unsuccessful and an error message is displayed.

**Cleanup**: Logout

### 7.3 LG.GT.01

**TC_ID**: LG.GT.01

**Purpose**: To verify that a company user can log in with a valid user ID and password.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 5 Minutes

**Dependency**: Add User test cases should pass.

**Setup**: A company user should be created.

**Procedure**:
1. Navigate to the login page.
2. Enter a valid company user ID and password.
3. Click on the “Login” button.
4. Confirm that the login is successful and the user is redirected to the appropriate landing page.

**Cleanup**: Logout

### 7.4 LG.GT.02

**TC_ID**: LG.GT.02

**Purpose**: To ensure that a company user cannot log in by entering a user ID and leaving the password field blank.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 5 Minutes

**Dependency**: None

**Setup**: Company user ID must exist in the system.

**Procedure**:
1. Go to login page.
2. Enter a valid company user id.
3. Leave the password field blank.
4. Click on the “Login” button.
5. Verify that the login attempt fails and an error message regarding the blank password is displayed.

**Cleanup**: None

### 7.5 SU.UR.01

**TC_ID**: SU.UR.01

**Purpose**: To verify that a user can successfully register by providing all required information.

**Requirements**: 3.1

**Priority**: High

**Estimated Time Needed**: 5 Minutes

**Dependency**: None

**Setup**: None

**Procedure**:
1. Navigate to the sign-up page.
2. Fill in all required fields including personal and security information.
3. Submit the registration form.
4. Confirm that registration is successful and a confirmation message is displayed.

**Cleanup**: None

### 7.6 SU.UR.02

**TC_ID**: SU.UR.02

**Purpose**: To ensure that the registration process fails if one or more required fields are missing.

**Requirements**: 3.1

**Priority**: High

**Estimated Time Needed**: 5 Minutes

**Dependency**: None

**Setup**: None

**Procedure**:
1. Go to the sign-up page.
2. Fill in all but one of the required fields.
3. Attempt to submit the registration form.
4. Verify that the registration is unsuccessful and an error message is displayed indicating the missing information.

**Cleanup**: None

### 7.7 AC.NC.01

**TC_ID**: AC.NC.01

**Purpose**: To verify that an admin user can successfully add a new customer by providing all required information.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 5 Minutes

**Dependency**: Admin user must be logged in.

**Setup**: None

**Procedure**:
1. Log in as an admin and navigate to the "Add New Customer" section.
2. Fill in all required fields for the new customer.
3. Submit the form to add the new customer.
4. Verify that the new customer is added successfully and a confirmation message is displayed.

**Cleanup**: Logout

### 7.8 AC.NC.02

**TC_ID**: AC.NC.02

**Purpose**: To ensure the system prevents the addition of a new customer if required fields are missing.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 5 Minutes

**Dependency**: Admin user must be logged in.

**Setup**: Log in as an admin

**Procedure**:
1. Navigate to the "Add New Customer" section.
2. Fill in some but not all required fields for the new customer.
3. Attempt to submit the form to add the new customer.
4. Verify that the system prevents the addition and displays an error message indicating the missing information.

**Cleanup**: Log out, if necessary.

### 7.9 EC.CI.01

**TC_ID**: EC.CI.01

**Purpose**: To verify that an admin user can successfully update an existing customer's information by providing all required fields.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 5 Minutes

**Dependency**: Admin user must be logged in and at least one customer exists.

**Setup**: Log in as an admin

**Procedure**:
1. Go to the customer list and select an existing customer to edit.
2. Update all required fields with new information.
3. Submit the updated information.
4. Confirm that the customer's information is updated successfully and a confirmation message is displayed.

**Cleanup**: Log out.

### 7.10 EC.CI.02

**TC_ID**: EC.CI.02

**Purpose**: To ensure that the system prevents the update of a customer's information if required fields are missing.

**Requirements**: 3.3

**Priority**: Low

**Estimated Time Needed**: 5 Minutes

**Dependency**: Admin user must be logged in and at least one customer exists.

**Setup**: Log in as an admin

**Procedure**:
1. Select an existing customer to edit.
2. Remove data from one or more required fields.
3. Attempt to submit the updates.
4. Verify that the update is unsuccessful and an error message is displayed indicating the missing information.

**Cleanup**: Log out.

### 7.11 VP.PV.01

**TC_ID**: VP.PV.01

**Purpose**: To verify that users can successfully view a list of projects and access details for each.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 5 Minutes

**Dependency**: User must be logged in; at least one project exists.

**Setup**: None

**Procedure**:
1. Log in and navigate to the projects list page.
2. Click on any project to view its detailed information.
3. Confirm that the list of projects is displayed and detailed information is accessible for each selected project.

**Cleanup**: Log out, if necessary.

### 7.12 AP.PC.01

**TC_ID**: AP.PC.01

**Purpose**: To verify that admin users can create a new project by providing all necessary details.

**Requirements**: 3.2

**Priority**: Medium

**Estimated Time Needed**: 10 Minutes

**Dependency**: Admin user must be logged in.

**Setup**: Log in as an admin.

**Procedure**:
1. Navigate to the "Add Project" section.
2. Fill in all required fields with valid project details.
3. Submit the form to create the project.
4. Verify that the new project is created successfully, and a confirmation message is displayed.

**Cleanup**: Log out, if necessary.

### 7.13 AP.PC.02

**TC_ID**: AP.PC.02

**Purpose**: To ensure that the system prevents the creation of a new project if required details are missing.

**Requirements**: 3.3

**Priority**: Low

**Estimated Time Needed**: 10 Minutes

**Dependency**: Admin user must be logged in.

**Setup**: Log in as an admin.

**Procedure**:
1. Go to the "Add Project" section.
2. Fill in the form but leave one or more required fields empty.
3. Attempt to submit the form.
4. Verify that the project creation is unsuccessful and an error message is displayed indicating the missing information.

**Cleanup**: Log out, if necessary.
