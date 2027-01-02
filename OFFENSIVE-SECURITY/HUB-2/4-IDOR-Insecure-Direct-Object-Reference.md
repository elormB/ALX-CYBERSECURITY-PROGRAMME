# IDOR: Insecure Direct Object Reference

## 1. Background

Insecure Direct Object Reference (IDOR) is an access control vulnerability that occurs when an application exposes references to internal objects, such as user accounts, profiles, records, or files, without properly verifying whether the requesting user is authorised to access them.

The vulnerability commonly occurs when applications rely on user-supplied identifiers, such as sequential numeric IDs in URLs or API requests, without performing appropriate server-side authorisation checks.

This assessment examines an intentionally vulnerable web application in which a regular authenticated user is expected to access only their own profile. The application is evaluated to determine whether modifying user identifiers can expose the profiles and sensitive information of other users, including an administrator.

## 2. Objectives

The primary objective is to identify and assess an IDOR vulnerability by manipulating user object references and evaluating the application's access control mechanisms.

The specific objectives are to:

- Access the authenticated user's profile and establish a baseline.
- Examine how user identifiers are incorporated into profile URLs.
- Manipulate profile identifiers to test access to other users' records.
- Identify whether the administrator's profile can be accessed without appropriate privileges.
- Examine the exposure of sensitive information, including password hashes.
- Evaluate the application's user enumeration functionality.
- Understand the security implications of missing object-level authorisation checks.

## 3. Scope and Limitations

### Scope

The assessment is restricted to the intentionally vulnerable IDOR challenge environment.

The following components are included:

- Authenticated user profile functionality.
- Profile access through URL-based user identifiers.
- Sequential user ID manipulation.
- User enumeration through the `/api/users` endpoint.
- Administrator profile access.
- Exposure of sensitive profile information.

### Limitations

- Testing is restricted to the provided educational environment.
- No external systems or real user accounts are targeted.
- Assessment results are based on the application's observable responses.
- No attempt is made to crack password hashes or use exposed credentials against other services.

## 4. Legal and Ethical Disclaimer

This assessment is conducted exclusively for educational purposes within an intentionally vulnerable laboratory environment. The techniques demonstrated are intended to improve understanding of access control weaknesses and their potential security implications.

IDOR testing should only be performed on systems for which explicit authorisation has been granted. Accessing other users' information without permission may constitute unauthorised access and violate applicable privacy and cybersecurity regulations.

## 5. Lab Initialization and Access

To begin the practical, the lab was confirmed to be active and accessible:

1. The training-shell terminal was launched and Hub 2 was started.
2. The running command was executed to validate that the environment was live: running # expected output: `hub-2 running`.
3. The browser was opened and the interface was accessed via http://localhost
4. Navigation proceeded to the **web security challenge** section and then to **Insecure Direct Object Reference**.
5. All the required tasks were initiated and completed

## 6. Challenge Overview

The challenge presents a web application containing an IDOR vulnerability in its user profile functionality.

An authenticated session is provided for a regular user with the following account details:

| Attribute | Initial Value |
|---|---|
| User ID | 3 |
| Username | guest |
| Email | guest@company.com |
| Role | guest |
| Access Level | Limited access |

Under the intended access control policy, the authenticated user should only be able to view their own profile.

However, the application uses predictable sequential user identifiers in its profile URLs. This creates an opportunity to investigate whether changing the identifier allows access to other users' information.

The administrator account is assigned User ID `1`, making it a primary target for the authorised laboratory assessment.

### Challenge Goals

The assessment focuses on four primary goals:

1. **Administrator Profile Access:** Determine whether the administrator's profile can be accessed by modifying the user ID.
2. **Password Hash Exposure:** Examine whether sensitive authentication information is disclosed through unauthorised profile access.
3. **User Enumeration:** Determine whether the API endpoint exposes information about multiple registered users.
4. **Access Control Evaluation:** Establish whether the application properly enforces object-level authorisation.

## 7. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Web Browser | Accessing the challenge application and examining profile responses. |
| Browser Developer Tools | Inspecting requests, URLs, and application responses. |
| Linux Terminal | Executing HTTP requests and testing sequential identifiers. |
| cURL | Sending requests to profile and API endpoints. |
| HTTP Protocol | Understanding client-server communication and resource retrieval. |

## 8. Technical Concepts

### 8.1 Insecure Direct Object Reference

IDOR occurs when an application exposes an object identifier but fails to verify whether the authenticated user has permission to access the referenced object.

For example, an application may use the following URL:

`/idor1/profile/3`

If the server only checks whether a user is authenticated, rather than whether the requested profile belongs to that user or is otherwise accessible, changing the identifier may expose another user's information.

### 8.2 Object-Level Authorisation

Object-level authorisation determines whether a particular user is permitted to access or modify a specific resource.

Authentication establishes the identity of a user, whereas authorisation determines what that user is allowed to do.

A user being successfully authenticated does not automatically grant permission to access every profile within the application.

### 8.3 Sequential Identifier Enumeration

Sequential identifier enumeration involves systematically testing predictable object identifiers to identify accessible resources.

When an application assigns user IDs in a predictable sequence, an attacker may attempt to retrieve records belonging to other users by modifying the identifier.

### 8.4 API User Enumeration

An API endpoint that returns user records can expose information about multiple accounts if appropriate access controls are not enforced.

In this challenge, the `/api/users` endpoint is examined to determine whether user information can be retrieved beyond the authenticated user's authorised access level.

### 8.5 Sensitive Information Disclosure

Unauthorised profile access may expose personal information, account details, administrative information, and password hashes.

Password hashes are sensitive authentication data. Although hashes are not plaintext passwords, their disclosure can create additional risks if weak passwords or outdated hashing mechanisms are used.

## 9. Assessment Methodology

The assessment follows a structured approach to identify and validate potential IDOR behaviour.

### Step 1: Access the Challenge Application

The IDOR challenge page was accessed through the browser to examine the application interface, authentication state, and available profile functionality.

### Step 2: Examine the Authenticated User Profile

The initial profile was inspected to establish the authenticated user's identity and determine the assigned user identifier.

The baseline account details were recorded:

- User ID: `3`
- Username: `guest`
- Role: `guest`

This information established the profile that the authenticated user was expected to access.

### Step 3: Examine Profile URL Structure

The profile URL structure was examined to understand how user identifiers were incorporated into resource requests.

The following endpoint patterns were identified as test targets:

```text
/idor1/profile/1
/idor1/profile/2
/idor1/profile/4
/idor1/profile/5
```

These identifiers were selected to determine whether the application enforced ownership-based access restrictions.

### Step 4: Perform Direct ID Manipulation

The user identifier in the profile URL was modified to reference other accounts.

The application responses were examined to determine whether access was restricted to the authenticated user's profile or whether other user records could be retrieved.

### Step 5: Perform Sequential User Enumeration

Sequential identifiers were considered to assess whether multiple user profiles could be discovered systematically.

The following command represents the enumeration approach:

```bash
for i in {1..10}; do
  curl -s "/idor1/profile/$i"
done
```

The objective was to examine the responses associated with different user identifiers and identify accessible records.

### Step 6: Examine the API Endpoint

The user enumeration endpoint was identified as:

```http
GET /api/users
```

A request to this endpoint was considered to determine whether the application disclosed user records without applying appropriate authorisation restrictions.

### Step 7: Examine Administrator Information

User ID `1` was identified as the administrator profile target.

The returned profile information was examined for evidence of unauthorised access and exposure of sensitive administrative information, including password hashes.

### Step 8: Analyse the Results

The responses obtained from the profile and API requests were evaluated to determine whether the application's access control mechanisms were functioning correctly.

Particular attention was given to whether the server validated the relationship between the authenticated user and the requested profile.

## 10. Findings and Analysis

*This section should be completed using the actual responses obtained during testing.*

The assessment is intended to establish whether changing the profile identifier allows a regular authenticated user to access records belonging to other accounts.

The following observations should be documented as evidence is collected:

| Test Area | Expected Secure Behaviour | Evidence to Examine |
|---|---|---|
| Own profile access | User can access their own profile. | Successful retrieval of User ID 3. |
| Other profile access | Unauthorised requests are denied. | Response to modified profile identifiers. |
| Administrator profile | Regular user cannot access administrator information. | Response from `/idor1/profile/1`. |
| Sequential enumeration | Unauthorised user records remain inaccessible. | Responses from multiple sequential IDs. |
| API enumeration | User data is restricted to authorised access. | Response from `/api/users`. |
| Password hash exposure | Authentication data is not disclosed to unauthorised users. | Returned administrator profile fields. |

### Potential Security Finding

If the application returns another user's profile after the identifier is modified, the behaviour confirms an object-level authorisation failure.

If the administrator's password hash is also returned, the vulnerability results in additional sensitive information disclosure.

The presence of sequential identifiers may make enumeration easier, but predictable identifiers alone do not constitute an IDOR vulnerability. The underlying issue is the absence or failure of appropriate authorisation checks.

## 11. Security Risks and Potential Impact

An exploitable IDOR vulnerability can result in several security consequences:

- **Unauthorised Data Access:** Personal information belonging to other users may be exposed.
- **Privacy Violations:** User records and confidential account information may be accessed without permission.
- **Administrative Information Disclosure:** Administrator profiles may expose privileged account details.
- **Credential Exposure:** Password hashes and other authentication-related information may be disclosed.
- **User Enumeration:** Attackers may identify registered accounts and collect information about the application's users.
- **Privilege Escalation:** If additional administrative operations also lack authorisation checks, the vulnerability may contribute to unauthorised privileged actions.
- **Regulatory and Compliance Risks:** Exposure of personal information may result in violations of applicable data protection requirements.

## 12. Security Recommendations and Mitigation

The following measures are recommended to prevent IDOR vulnerabilities:

### 12.1 Implement Server-Side Authorisation

Every request involving access to a user object should be validated against the authenticated user's permissions.

The server should verify that the requesting user owns the requested resource or has an explicitly authorised role.

### 12.2 Enforce Object Ownership Validation

Profile access should be restricted to records associated with the authenticated user unless an authorised administrative operation is being performed.

### 12.3 Use Indirect Object References

Where appropriate, unpredictable identifiers or indirect reference mechanisms can reduce the ease of resource enumeration.

However, random identifiers should supplement rather than replace proper authorisation checks.

### 12.4 Apply Consistent Access Controls

The same authorisation policies should be enforced across web routes, API endpoints, and other resource access mechanisms.

Securing the profile page while leaving the API endpoint exposed does not provide adequate protection.

### 12.5 Follow the Principle of Least Privilege

Users should only receive access to the resources and operations required for their responsibilities.

Regular users should not be able to retrieve administrative information without explicit authorisation.

### 12.6 Minimise Sensitive Data Exposure

Password hashes, authentication tokens, and other confidential information should never be included in ordinary profile responses.

Sensitive authentication information should be stored and handled using appropriate security controls.

## 13. Lessons Learned

The assessment highlights the importance of implementing proper authorisation mechanisms in web applications.

Key lessons include:

- Authentication and authorisation are separate security controls.
- User-controlled object identifiers must never be trusted without server-side validation.
- Predictable identifiers can make systematic resource enumeration easier.
- API endpoints require the same level of access control as browser-facing pages.
- Administrative records require appropriate protection against unauthorised access.
- Sensitive authentication information should not be exposed through profile responses.
- Object-level authorisation should be enforced consistently across the application.

## 14. Troubleshooting
When commands failed or services did not respond:

1. Confirm correct environment

```bash
echo $SHELL
#expected outcome
training-shell
```

2. If incorrect

```bash
cd ~/lab
./start_script.sh
```

3. Confirm lab status

```bash
running
```

4.  Ensure Kali VM is active
5. Restart session if necessary.

## 15. Conclusion

The IDOR assessment provides an opportunity to examine how web applications manage access to user-specific resources and enforce object-level authorisation.

By inspecting profile URLs, manipulating user identifiers, and examining API responses, the assessment evaluates whether a regular authenticated user can access information belonging to other accounts.

The security of the application depends on the server's ability to validate each requested resource against the permissions of the authenticated user. Where these checks are missing or improperly implemented, an IDOR vulnerability may expose sensitive user and administrative information.

Implementing consistent server-side authorisation, ownership validation, and least-privilege access controls is essential to preventing unauthorised access to application resources.

## 16. Key Takeaway

*A user being authenticated does not mean they are authorised to access every resource in an application. Every object-level request must be validated against the user's permissions on the server.*