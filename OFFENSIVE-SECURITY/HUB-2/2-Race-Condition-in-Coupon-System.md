# Race Condition in Coupon Redemption

## 1. Background

Race conditions are security vulnerabilities that occur when multiple operations access or modify shared resources concurrently, and the final outcome depends on the timing or execution order of those operations.

In web applications, race conditions can occur when a server processes simultaneous requests without properly synchronising access to shared data. This can allow multiple requests to pass the same validation checks before the application updates the relevant database records.

This challenge, **RACE1: Race Condition in Coupon Redemption**, demonstrates a vulnerability in a simulated coupon redemption system. The application is designed to allow each coupon to be redeemed only once per user. However, improper handling of concurrent requests creates an opportunity to bypass this restriction.

The challenge introduces the Time-of-Check to Time-of-Use (TOCTOU) vulnerability, where a system checks whether a coupon has been redeemed before performing the redemption operation. If multiple requests perform this check before the redemption status is updated, the same coupon may be redeemed multiple times.

## 2. Objectives

The primary objective was to identify and understand how race conditions can affect the integrity of web application transactions.

The specific objectives were to:

- Understand the principles behind race condition vulnerabilities.
- Identify weaknesses in concurrent request processing.
- Examine how simultaneous requests can bypass one-time coupon restrictions.
- Understand the relationship between TOCTOU vulnerabilities and business logic flaws.
- Observe how concurrent coupon redemption requests may affect account balances.
- Identify appropriate techniques for preventing race conditions in web applications.


## 3. Scope and Limitations

### Scope

The assessment was conducted within the authorised Web Challenge Hub training environment.

The assessment covered:

- The simulated coupon redemption functionality.
- The application's one-time coupon redemption restriction
- Concurrent HTTP request processing.
- The rapid-fire attack functionality.
- Account balance and redemption history monitoring.
- The potential impact of repeated coupon redemption.

### Limitations

- Testing was restricted to the intentionally vulnerable training application.
- No external systems or production applications were targeted
- Findings were limited to the functionality exposed by the challenge.
- Actual exploitation results must be verified through application responses and redemption history.
- The assessment did not establish whether other application components contain similar vulnerabilities.

## 4. Legal and Ethical Disclaimer
- This exercise was conducted for educational and cybersecurity training purposes within an intentionally vulnerable web application.

- Race condition testing can cause duplicate transactions, financial inconsistencies, and service disruption when performed against real applications.

- All testing should be restricted to systems for which explicit authorisation has been obtained. The techniques demonstrated in this assessment must not be used to manipulate financial transactions or bypass business restrictions on unauthorised systems.
  
## 5. Lab Initialization and Access

To begin the practical, the lab was confirmed to be active and accessible:

1. The training-shell terminal was launched and Hub 2 was started.
2. The running command was executed to validate that the environment was live: running # expected output: `hub-2 running`.
3. The browser was opened and the interface was accessed via http://localhost
4. Navigation proceeded to the **web security challenge** section and then to **Race Condition in Coupon System**.
5. All the required tasks were initiated and completed

## 6. Challenge Overview

The challenge involved a simulated online coupon redemption system containing an intentional race condition vulnerability.
The application provided a test account with an initial balance of $100.00 and four available coupons.

| Coupon     | Description               | Value   | Maximum Uses |
|------------|---------------------------|--------:|-------------:|
| WELCOME50  | Welcome bonus             | $50.00  | 1            |
| PREMIUM100 | Premium member bonus      | $100.00 | 1            |
| SAVE25     | Discount on next purchase | 25%     | 1            |
| LUCKY777   | Lucky bonus               | $77.77  | 1            |

Under normal operating conditions, each coupon should only be redeemed once per user.

However, the application was intentionally designed with a processing delay of approximately 200 milliseconds. This delay creates a timing window during which multiple concurrent requests may evaluate the coupon's redemption status before the system updates it.

The objective was to use concurrent requests to exploit this timing weakness and potentially increase the account balance beyond the intended redemption limit.

## 7. Tools and Technologies Used

| Tool / Technology   | Purpose                                                       |
|---------------------|---------------------------------------------------------------|
| Kali Linux          | Security testing environment                                  |
| Web Browser         | Accessing and interacting with the challenge application      |
| Web Developer Tools | Inspecting application behaviour and browser requests         |
| JavaScript          | Understanding and interacting with browser-side functionality |
| HTTP                | Communication between the browser and application server      |
| Concurrent Requests | Testing simultaneous coupon redemption operations             |
| Web Challenge Hub   | Intentionally vulnerable training application                 |

## 8. Technical Concepts

### 8.1 Race Condition

A race condition occurs when multiple processes or requests access shared resources simultaneously, and the outcome depends on the order in which their operations execute.

In this challenge, multiple requests attempt to redeem the same coupon before its redemption status is updated.

### 8.2 Time-of-Check to Time-of-Use (TOCTOU)

TOCTOU occurs when a system checks a condition at one point in time but performs the associated operation later.

1. The vulnerable redemption process can be represented as:

2. The application receives a coupon redemption request.

3. The application checks whether the coupon has already been redeemed.

4. The coupon is confirmed as unused.

5. The application waits during the processing interval.

6. The account balance is updated.

7. The coupon redemption status is updated.

If several requests complete the validation stage before the redemption status changes, they may all proceed using the same outdated information.

### 8.3 Concurrent Request Processing

Concurrency allows multiple operations to execute during overlapping periods.

The `rapid-fire` functionality in this challenge is intended to submit several coupon redemption requests simultaneously. This tests whether the application can correctly coordinate operations that modify the same account and coupon records.

### 8.4 Business Logic Bypass

Business logic vulnerabilities occur when an application fails to enforce its intended operational rules.

In this scenario, the business rule specifies that each coupon can only be redeemed once per user. If concurrent requests result in repeated redemptions, the application has failed to enforce that restriction.

## 9. Assessment Methodology

### Step 1: Access the Challenge Environment

- The Web Challenge Hub was accessed through the local browser interface.

- The RACE1 challenge page was opened to examine the coupon redemption functionality and understand the intended security restriction.

### Step 2: Examine the Initial Account State

- The account information was reviewed before testing.
- The initial account balance and redemption count provided a baseline for identifying changes after testing.
  
| Account Attribute | Initial Value                                      |
|-------------------|---------------------------------------------------:|
| Username          | testuser                                           |
| Email             | testuser@example.com                               |
| Account Balance   | $100.00                                            |
| Starting Balance  | $100.00                                            |
| Total Redemptions | 0                                                  |


*The screenshot below shows the details of the initial account state before the race condition assessment was performed. It provides the baseline account balance, starting balance, username, email address, and total redemption count against which the results of subsequent testing were evaluated.*

![initial account](./Screenshots-Race-Condition/initialaccount.png)

### Step 3: Examine Available Coupons

- The available coupons were reviewed to identify their values and redemption restrictions.

- Each coupon had a maximum usage limit of one redemption per user.

- This restriction represented the business rule that the assessment was intended to evaluate.

*The screenshot below shows the available coupons and their respective redemption values and usage restrictions. Each coupon was configured with a maximum redemption limit of one use per user, establishing the business rule evaluated during the race condition assessment.*

![Available Coupons](./Screenshots-Race-Condition/availablecoupons.png)

### Step 4: Examine the Rapid-Fire Attack Panel

- The rapid-fire attack panel was examined to understand how the application supported concurrent coupon redemption requests.

- The panel provided options for selecting a coupon and specifying the number of concurrent requests.

- The functionality was designed to send multiple redemption requests within a short period, potentially exploiting the application's processing delay.

*The screenshot below shows the Rapid Fire Attack Panel, which provides the functionality for testing concurrent coupon redemption requests. The panel allows a coupon to be selected and the number of concurrent requests to be specified. This feature was used to assess whether simultaneous requests could exploit the application's processing delay and bypass the one-time redemption restriction.*

![Rapid Fire Attack Panel](./Screenshots-Race-Condition/rapid_fire_attack_panel.png)

### Step 5: Perform Concurrent Redemption Testing

- A coupon was selected for testing, and the rapid-fire functionality was used to initiate concurrent redemption requests within the authorised training environment.

- The objective was to determine whether the application correctly enforced the one-use restriction when multiple requests attempted to redeem the same coupon.

- The assessment focused on the relationship between request concurrency, coupon validation, and the final account balance.

### Step 6: Examine the Results

- The account balance, total redemption count, and redemption history were identified as the primary indicators for evaluating the outcome.

- The following conditions were considered:

  1. Whether the coupon was redeemed more than once.
  2. Whether the account balance increased beyond the coupon's intended value.
  3. Whether multiple successful redemption records were created.
  4. Whether the application rejected duplicate requests.
  5. Whether the final account state remained consistent.

*The following screenshots present the results obtained after executing the race condition attack against the coupon redemption system. They provide visual evidence of the application's behaviour under concurrent request processing, highlighting changes in the account balance, redemption statistics, and coupon redemption history. The results demonstrate how simultaneous requests can exploit the application's processing delay and potentially bypass the intended one-time coupon redemption restriction.*

![001](./Screenshots-Race-Condition/1.png)

![002](./Screenshots-Race-Condition/2.png)

![003](./Screenshots-Race-Condition/3.png)

![004](./Screenshots-Race-Condition/4.png)

![005](./Screenshots-Race-Condition/5.png)

![006](./Screenshots-Race-Condition/6.png)

*The screenshot below illustrates the increase in the account balance following the successful execution of the Rapid Fire Attack. Multiple concurrent coupon redemption requests were processed, resulting in additional account credits beyond the intended single-redemption limit. This demonstrates how the race condition vulnerability was exploited to bypass the coupon redemption restriction and manipulate the account balance.*

![007](./Screenshots-Race-Condition/7.png)

### Step 7: Observation
The successful execution of the race condition attack resulted in an alteration in the total number of possible coupon redemptions. Multiple concurrent requests were processed within the application's timing window, allowing the same coupon to be redeemed beyond its intended one-time usage restriction. This indicates that the application failed to properly synchronise concurrent redemption operations, resulting in a breakdown of its business logic controls.

### Step 8: Conclusion
The increase in the total redemption count demonstrates the successful exploitation of the race condition vulnerability. The application was unable to consistently enforce its one-redemption-per-user policy when processing simultaneous requests. This confirms the importance of implementing atomic transactions, database-level constraints, and appropriate concurrency controls to prevent duplicate transactions and maintain application data integrity.

## 10. Findings and Analysis

The challenge description identifies a potential race condition caused by non-atomic coupon validation and redemption operations.

**Important:** These are vulnerability characteristics described by the challenge. Actual duplicate redemption, balance manipulation, and successful exploitation should only be reported as confirmed findings after observing the application results.

## 11. Security Risks and Potential Impact

### 11.1. Financial Loss

Repeated coupon redemption could allow users to obtain credits or discounts beyond their authorised limits, resulting in direct financial losses.

### 11.2. Transaction Integrity

Multiple requests may create inconsistent transaction records, making it difficult to determine the legitimate account balance and redemption history.

### 11.3. Business Logic Manipulation

An attacker could potentially bypass restrictions intended to prevent repeated use of promotional benefits.

### 11.4. Inventory and Resource Management

Similar race conditions in other application functions could allow limited resources, promotional items, or inventory to be allocated multiple times.

### 11.5. Service Disruption

Large numbers of concurrent requests could increase server workload and affect application availability.


## 12. Security Recommendations and Mitigation

### 12.1. Implement Atomic Database Transactions

Coupon validation and redemption should be performed within a single database transaction.

This ensures that the validation and account update operations are treated as one logical operation.

For example:

```
BEGIN;

-- Validate coupon eligibility.
-- Record the redemption.
-- Update the account balance.

COMMIT;
```
If an operation fails, the transaction should be rolled back.

### 12.2. Implement Database-Level Unique Constraints

A database-level uniqueness constraint should prevent the same user from redeeming the same coupon more than once.

For example:
```
ALTER TABLE coupon_redemptions
ADD CONSTRAINT unique_user_coupon
UNIQUE (user_id, coupon_id);
```

This provides an additional enforcement mechanism even when multiple requests reach the application simultaneously.

### 12.3. Apply Proper Locking Mechanisms

Row-level locking can prevent concurrent transactions from modifying the same coupon record without coordination.

For example, a database transaction can use:

```
SELECT *
FROM coupons
WHERE coupon_id = 1
FOR UPDATE;
```

The appropriate locking strategy depends on the database system and application architecture.

### 12.4. Use Conditional Updates

Coupon redemption should be performed through an atomic conditional update rather than separate validation and modification operations.

For example:

```
UPDATE coupons
SET redeemed = TRUE
WHERE coupon_id = 1
AND redeemed = FALSE;
```

The application should verify the number of affected rows. Only a request that successfully changes the coupon state should proceed with the associated credit.

### 12.5. Implement Idempotency

Idempotency keys should be used to ensure that repeated submissions of the same transaction do not create duplicate operations.

This is particularly important when users retry requests because of network delays or unexpected responses.

### 12.6. Perform Server-Side Validation

Coupon eligibility, redemption limits, account ownership, and credit values must be validated on the server.

Client-side restrictions should not be treated as reliable security controls.

### 12.7. Implement Transaction Monitoring

Application logs should capture coupon redemption attempts, transaction identifiers, account identifiers, timestamps, and rejected duplicate requests.

Monitoring can help identify suspicious redemption patterns and potential exploitation attempts.

## 13. Lessons Learned

The following lessons were identified through the challenge:

1. Race conditions can expose weaknesses in application business logic.
   
2. Concurrent requests can cause unexpected results when shared resources are not properly protected.

3. TOCTOU vulnerabilities occur when validation and execution are separated.

4. Processing delays can increase the opportunity for concurrent operations to overlap.

5. Client-side controls alone cannot enforce sensitive transaction restrictions.

6. Database transactions and unique constraints provide important protection against duplicate operations.

7. Idempotency is essential for safely handling repeated transaction requests.

8. Security testing should consider concurrent execution, not only individual request behaviour.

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

1. The RACE1 challenge demonstrates how race conditions can compromise the integrity of web application transactions.

2. The vulnerability arises when multiple concurrent requests can validate the same coupon before the application updates its redemption status. This creates a TOCTOU timing window that may allow the one-time coupon restriction to be bypassed.

3. The assessment highlights the importance of atomic database transactions, proper locking mechanisms, database-level uniqueness constraints, idempotent operations, and server-side validation.

4. Race condition testing should form part of web application security assessments, particularly for systems that process financial transactions, account credits, promotional benefits, and other operations involving shared resources.

## 16. Key Takeaway

A security control is not reliable simply because it works when requests are processed individually. It must also remain effective when multiple requests attempt to access or modify the same resource concurrently.