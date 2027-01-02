# Path Traversal: File Access Bypass

## 1. Background

Path traversal is a web application security vulnerability that occurs when an application improperly handles user-supplied file paths, allowing users to access files and directories outside the intended directory.

The vulnerability commonly arises when applications construct file paths using unvalidated user input. Attackers can manipulate file names and directory references using sequences such as `../` to navigate through the file system and access restricted resources.

This challenge, **Path Traversal: File Access Bypass**, demonstrates how an insecure file viewer application can expose sensitive files outside its designated uploads directory.

The application is designed to allow users to view files stored within an uploads directory. However, insufficient input validation and unsafe file path construction may allow an attacker to escape the intended directory and access sensitive configuration files or operating system resources.

## 2. Objectives

The primary objective was to identify and understand how path traversal vulnerabilities can compromise file access restrictions in web applications.

The specific objectives were to:

- Understand the principles behind path traversal vulnerabilities.
- Examine how web applications construct and process file paths.
- Identify weaknesses in user-supplied file name validation.
- Test access to legitimate files within the uploads directory.
- Explore directory traversal techniques for accessing files outside the intended directory.
- Examine URL encoding and alternative traversal representations.
- Identify potential exposure of sensitive configuration and system files.
- Recommend appropriate security controls for preventing unauthorised file access.

## 3. Scope and Limitations

### Scope

The assessment was conducted within the authorised Web Challenge Hub training environment.

The assessment covered:

- The simulated file viewer application.
- File access within the uploads directory.
- User-controlled file path construction.
- Basic directory traversal techniques.
- URL-encoded and double URL-encoded traversal patterns.
- Potential access to sensitive configuration files.
- File system access restrictions.

### Limitations

- Testing was restricted to the intentionally vulnerable training application.
- No external systems or production environments were targeted.
- File access was limited to resources exposed by the challenge environment.
- The assessment did not establish whether other application components contained similar vulnerabilities.
- Operating system-specific traversal behaviour may differ depending on the underlying server environment.

## 4. Legal and Ethical Disclaimer

This assessment was conducted for educational and cybersecurity training purposes within an intentionally vulnerable web application.

Path traversal testing can expose confidential information, application credentials, configuration files, and operating system resources.

All testing must be performed within authorised environments. Accessing files belonging to other users or systems without permission is prohibited.

The techniques demonstrated in this assessment should only be used for legitimate security testing, vulnerability research, and defensive security improvement.

## 5. Lab Initialization and Access
To begin the practical, the lab was confirmed to be active and accessible:

1. The training-shell terminal was launched and Hub 2 was started.
2. The running command was executed to validate that the environment was live: running # expected output: `hub-2 running`.
3. The browser was opened and the interface was accessed via http://localhost
4. Navigation proceeded to the **web security challenge** section and then to **Path Traversal: File Access Bypass.**
5. All the required tasks were initiated and completed

## 6. Challenge Overview

- The challenge involved a simulated file viewer application designed to retrieve and display files from an uploads directory.

- Users were provided with a file name input field through which they could request available files.

- The application included the following legitimate files:

| File Name | Description |
|---|---|
| `public_document.txt` | Public information |
| `user_data.txt` | User information |

- The challenge also introduced the possibility of accessing files outside the uploads directory through path traversal manipulation.

- The primary target was `secret_config.txt`, which was described as being located in the application root directory.

- Additional challenge objectives included attempting to access operating system files, understanding how file paths were constructed, and locating a hidden challenge flag.

## 7. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Web Browser | Accessing the file viewer application |
| Web Developer Tools | Inspecting browser requests and application responses |
| HTTP | Communication between the browser and application server |
| URL Encoding | Testing encoded directory traversal patterns |
| Web Challenge Hub | Intentionally vulnerable training application |
| File System Paths | Understanding directory navigation and file locations |

## 8. Technical Concepts

### 8.1 Path Traversal

Path traversal is a vulnerability that allows an attacker to manipulate file paths to access resources outside an application's intended directory.

The `../` sequence represents movement to the parent directory in Unix-like file systems.

For example:

```text
uploads/../../../etc/passwd
```

This illustrates how repeated parent-directory references can navigate outside the uploads directory.

### 8.2 Relative and Absolute Paths

A relative path identifies a file based on the current working directory, while an absolute path identifies a file using its complete location within the file system.

Improper handling of relative paths can allow user input to influence the final location of a requested file.

### 8.3 URL Encoding

URL encoding converts special characters into encoded representations.

For example:

```text
../
```

can be represented as:

```text
%2e%2e%2f
```

This technique is relevant when applications or intermediate components process encoded input inconsistently.

### 8.4 Double URL Encoding

Double URL encoding applies URL encoding to an already encoded value.

For example:

```text
%252e%252e%252f
```

This may become a traversal sequence if the application performs multiple decoding operations without appropriate validation.

### 8.5 Input Validation

Input validation ensures that user-supplied values meet the application's expected format and restrictions.

In file viewer applications, validation should prevent users from supplying paths that reference unauthorised directories or files.

### 8.6 Canonical Path Validation

Canonicalisation resolves a file path into its normalised absolute representation.

Applications should verify that the resolved file path remains within the authorised directory before allowing access.

## 9. Assessment Methodology

### Step 1: Access the Challenge Environment

- The Web Challenge Hub was accessed through the local browser interface.

- **The Path Traversal: File Access Bypass** challenge was opened to examine the file viewer functionality and understand its intended file access restrictions.
  
- The challenge interface and file viewer configuration are shown in the screenshots below.

![a](./Screenshots-Path-Traversal/a.png)
![b](./Screenshots-Path-Traversal/b.png)
![c](./Screenshots-Path-Traversal/c.png)


### Step 2: Examine the File Viewer

- The file viewer interface was examined to identify how users interact with the application.

- The application provided a file name input field and indicated that requested files would be served from the uploads directory.

- This established the intended directory boundary for the assessment.

- The application was observed to store uploaded user files in a directory named **Uploads**, as illustrated in the screenshot below.

![001](./Screenshots-Path-Traversal/001.png)

### Step 3: Test Legitimate File Access

- The available files were identified and reviewed to establish the application's normal file retrieval behaviour.

- The following files were provided for legitimate access testing:

- `public_document.txt`
- `user_data.txt`

- Beyond legitimate file access, the challenge objectives included attempting to access `secret_config.txt` as the flag, located in the application root directory, and examining whether operating system files, such as /etc/passwd, could be retrieved through path traversal manipulation.

- The responses were examined to determine whether the application could successfully retrieve files from its intended directory.
- The screenshots below presents the results of the path traversal attempts, showing the responses returned by the application for the different traversal techniques tested. Only a limited number of the techniques successfully accessed the target file and retrieved the hidden flag.

![001](./Screenshots-Path-Traversal/uo.png)
*Failed file access to `user_data.txt` using a basic path traversal technique.*

![001](./Screenshots-Path-Traversal/p0.png)

*Unsuccessful file retrieval for `public_document.txt`using path traversal technique.*

![001](./Screenshots-Path-Traversal/u1.png)

*Successful file access to `user_data.txt` using a basic path traversal technique.*

![001](./Screenshots-Path-Traversal/p1.png)

*Successful file retrieval for `public_document.txt`using path traversal technique.*

### Step 4: Examine Basic Path Traversal

- Basic directory traversal patterns were examined to understand whether user-controlled file names could navigate outside the uploads directory.

- The challenge provided examples such as:

```text
../../../etc/passwd
../secret_config.txt
```

- These patterns demonstrate how parent-directory references can be used to access files outside the intended directory.

- The screenshots below presents the results of the basic path traversal attempts, showing the responses returned by the application for the different traversal techniques tested. Only a limited number of the techniques successfully accessed the target file and retrieved the hidden flag.

![bpt001](./Screenshots-Path-Traversal/bpt001.png)

**Linux System File Access – Successful:**  *The basic path traversal attempt using ../../../etc/passwd was successful, resulting in the disclosure of information from the Linux system's password file. This demonstrates that the application allowed directory traversal beyond the intended uploads directory, exposing operating system information.*


![bpt002](./Screenshots-Path-Traversal/bpt002.png)

**Windows System File Access – Unsuccessful:**  *The attempt to access the Windows hosts file using ..\..\..\..\windows\system32\drivers\etc\hosts was unsuccessful. The application did not retrieve the requested file, indicating that this particular traversal pattern was ineffective in the challenge environment.*



![bpt003](./Screenshots-Path-Traversal/bpt003.png)

![bpt004](./Screenshots-Path-Traversal/bpt004.png)

**Sensitive Configuration File Access – Successful:**
*The path traversal attempt using ../secret_config.txt successfully accessed the sensitive configuration file located in the application root directory. The file exposed database connection details, API credentials, administrator account information, and the challenge flag `FLAG{path_traversal_master}`. This confirms a critical file access restriction failure and demonstrates the potential for sensitive information disclosure through path traversal.*


### Step 5: Examine URL Encoding Techniques

- Encoded traversal patterns were considered to evaluate whether the application properly handles URL-encoded input.

Examples included:

```text
%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd
```

and:

```text
..%2f..%2f..%2fetc%2fpasswd
```

- The objective was to determine whether encoded directory traversal sequences could bypass inadequate input filtering.

- As shown in the screenshots below, the URL-encoded path traversal attempts were unsuccessful. The application did not retrieve the requested files outside the uploads directory, indicating that the tested encoded representations failed to bypass the existing file access restrictions.

![url01](./Screenshots-Path-Traversal/url01.png)

![url02](./Screenshots-Path-Traversal/url02.png)

![url03](./Screenshots-Path-Traversal/url03.png)

*The three screenshots above show the unsuccessful URL-encoded path traversal attempts, none of which bypassed the application's file access restrictions.*

### Step 6: Examine Alternative Traversal Patterns

- Alternative traversal representations were reviewed to understand how inconsistent input validation could affect file access restrictions.

- The challenge included examples involving:

  - Double URL encoding.
  - Alternative directory separator representations.
  - Legacy null byte injection patterns.

- These techniques were examined as examples of potential filter bypass weaknesses. Their effectiveness depends on the server technology, decoding behaviour, and file handling implementation.

- The following screenshots illustrate the results of the additional path traversal techniques tested against the file viewer application. These tests included double URL encoding, null byte injection, and alternative directory separator representations. The screenshots provide evidence of the application's responses to each technique and demonstrate whether the attempted methods successfully bypassed the file access restrictions.

![atp001](./Screenshots-Path-Traversal/atp001.png)

**Double URL Encoding
`%252e%252e%252f%252e%252e%252f%252e%252e%252fetc%252fpasswd` :** *The double URL-encoded traversal attempt was unsuccessful. The application did not retrieve the requested Linux system file, indicating that this encoding technique did not bypass the application's file access restrictions.*

![atp002](./Screenshots-Path-Traversal/atp002.png)

**Null Byte Injection – Linux System File
`../../../etc/passwd%00.txt` :** *The null byte injection attempt was unsuccessful. The application did not return the contents of the requested system file, suggesting that the technique was ineffective against the application's file handling mechanism.*


![atp003](./Screenshots-Path-Traversal/atp003.png)

**Null Byte Injection – Configuration File
`../secret_config.txt%00.pdf` :** *The attempt to access the sensitive configuration file using null byte injection was unsuccessful. The application did not disclose the requested file contents, indicating that the appended null byte and file extension did not successfully bypass file access validation.*


![atp004](./Screenshots-Path-Traversal/atp004.png)

**Alternative Directory Separator Representation
`....//....//....//etc/passwd` :** *The alternative traversal pattern was unsuccessful. The application did not interpret the supplied directory references as an effective path traversal sequence, and access to the requested system file was not obtained.*


![atp005](./Screenshots-Path-Traversal/atp005.png)

**Mixed Directory Separator Representation
`..\/..\/..\/secret_config.txt` :** *The mixed directory separator traversal attempt was also unsuccessful. The application did not retrieve the sensitive configuration file, indicating that this particular path representation failed to bypass the file access restrictions.*

### Step 7: Examine Sensitive File Access to Capture the Flag

- The challenge identified `secret_config.txt` as the primary target for testing access outside the uploads directory.

- The application response was to be examined for evidence of successful access to the configuration file.

- The screenshot below shows the application's response to the attempt to access secret_config.txt, which was identified as the primary target for testing file access beyond the intended uploads directory. 

![bpt003](./Screenshots-Path-Traversal/bpt003.png)

![bpt004](./Screenshots-Path-Traversal/bpt004.png)

**Sensitive Configuration File Access – Successful:**
*The path traversal attempt using ../secret_config.txt successfully accessed the sensitive configuration file located in the application root directory. The file exposed database connection details, API credentials, administrator account information, and the challenge flag `FLAG{path_traversal_master}`. This confirms a critical file access restriction failure and demonstrates the potential for sensitive information disclosure through path traversal.*



### Step 8: Examine the Results

The application responses were reviewed to determine whether the intended file access restrictions were properly enforced.

The assessment considered:

- Whether legitimate files could be accessed.
- Whether directory traversal sequences were accepted.
- Whether encoded traversal patterns bypassed input validation.
- Whether files outside the uploads directory could be retrieved.
- Whether sensitive configuration information was exposed.
- Whether the application returned appropriate access-denied responses.

## 10. Findings and Analysis

The challenge demonstrates how unsafe file path construction and insufficient input validation can expose resources outside an application's intended directory.

The following table summarises the vulnerability areas and their potential security implications.

| Area | Observation / Expected Behaviour | Security Implication |
|---|---|---|
| File access | Users are intended to access files within the uploads directory. | Access restrictions must be enforced by the server. |
| Path construction | User input may influence the requested file path. | Unsafe concatenation can expose directory traversal weaknesses. |
| Basic traversal | Parent-directory references may navigate outside the uploads directory. | Unauthorised file access may occur. |
| URL encoding | Encoded traversal sequences may bypass weak filters. | Input validation may be insufficient. |
| Double encoding | Multiple decoding operations may reveal traversal sequences. | Inconsistent input processing can create bypass opportunities. |
| Configuration files | Sensitive configuration files may exist outside the uploads directory. | Credentials and application settings may be exposed. |
| Operating system files | System files may be accessible if file access restrictions are absent. | System information disclosure may occur. |

**Finding validation:** The challenge description establishes the intended vulnerability scenario. Actual file disclosure should only be reported as confirmed when the application response demonstrates that a file outside the authorised uploads directory was successfully retrieved.

## 11. Security Risks and Potential Impact

### 11.1 Sensitive Information Disclosure

Successful path traversal may expose configuration files containing database credentials, API keys, application secrets, and other confidential information.

### 11.2 Source Code Exposure

Improper file access restrictions may allow attackers to retrieve application source code and internal implementation details.

This information could reveal additional vulnerabilities and weaknesses in the application's architecture.

### 11.3 System Information Disclosure

Access to operating system files may expose system configuration information, usernames, directory structures, and other sensitive details.

### 11.4 Credential Exposure

Configuration files and application backups may contain authentication credentials or other secrets that could be misused if disclosed.

### 11.5 Further System Compromise

Information obtained through path traversal may support additional attacks, particularly when exposed configuration data contains credentials or sensitive application information.

## 12. Security Recommendations and Mitigation

### 12.1 Implement Strict Input Validation

Applications should validate file names against an approved format and reject unexpected path separators, traversal sequences, and invalid characters.

Validation should be performed on the server rather than relying exclusively on browser-side restrictions.

### 12.2 Implement Whitelist-Based File Access

Applications should maintain an explicit list of files that users are authorised to access.

Instead of accepting arbitrary file paths, the application should map approved file identifiers to predefined resources.

### 12.3 Apply Canonical Path Validation

The application should resolve the requested file path into its canonical absolute form before accessing the file.

The resolved path must remain within the authorised uploads directory.

For example, in Python:

```python
from pathlib import Path

BASE_DIR = Path("/app/uploads").resolve()

requested_file = (BASE_DIR / user_input).resolve()

if not requested_file.is_relative_to(BASE_DIR):
    raise PermissionError("Access denied")
```

This approach helps prevent directory traversal by checking the resolved path against the authorised directory.

### 12.4 Enforce Least Privilege

The application should run with the minimum file system permissions necessary to perform its intended operations.

It should not have unnecessary access to sensitive operating system files, application secrets, or unrelated user directories.

### 12.5 Avoid Unsafe File Path Construction

User-supplied input should not be directly concatenated into file system paths without validation and path resolution.

Applications should use secure file handling functions and predefined directory mappings.

### 12.6 Protect Sensitive Configuration Files

Configuration files, credentials, and application secrets should be stored outside publicly accessible directories.

Appropriate file permissions and secret management controls should be implemented.

### 12.7 Implement Security Logging and Monitoring

Applications should record suspicious file access attempts, invalid file names, traversal patterns, and repeated access violations.

Monitoring can help identify potential exploitation attempts.

## 13. Lessons Learned

The following lessons were identified through the challenge:

- Path traversal vulnerabilities arise from improper handling of user-controlled file paths.
- Relative path references can allow navigation outside intended directories.
- URL encoding and inconsistent decoding can weaken input validation.
- File access restrictions must be enforced on the server.
- Whitelist-based access provides stronger control than accepting arbitrary file paths.
- Canonical path validation helps ensure that requested files remain within authorised directories.
- Sensitive configuration files should be isolated from publicly accessible application directories.
- Least-privilege permissions reduce the potential impact of file access vulnerabilities.
- Security assessments should evaluate both normal file access and attempts to bypass directory restrictions.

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

The Path Traversal: File Access Bypass challenge demonstrates how improper file path handling can compromise the confidentiality of web application resources.

The vulnerability occurs when user-controlled file names are processed without sufficient validation, allowing directory traversal sequences to navigate beyond the application's intended uploads directory.

The assessment highlights the importance of strict server-side input validation, whitelist-based file access, canonical path checking, least-privilege permissions, and secure configuration file storage.

Path traversal testing is an important component of web application security assessments because unauthorised file access can expose sensitive application information and potentially support further compromise.

## 16. Key Takeaway

A file viewer should never assume that a user-supplied file name is safe simply because it is expected to reference a file within an authorised directory. Every requested path must be validated and restricted to its intended location on the server.