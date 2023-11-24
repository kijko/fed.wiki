## 1. Cel projektu
Celem projektu jest stworzenie prostego systemu bankowości internetowej obsługującego klientów banku, dając im możliwość dokonywania przelewów środków pomiędzy sobą

## 2. Wymagania funkcjonalne

### 2.1. Rodzaje użytkowników 

Aplikacja rozróżnia dwa typy użytkowników:
1. **Klient** - zlecający operację na koncie
2. **Bankier** - akceptujący/odrzucający daną operację

### 2.2. Kluczowe funkcjonalności klienta
- Widok danych użytkownika tj. imię, nazwisko, numer konta, stan konta
- Formularz zlecenia przelewu
- Widok historii przelewów ze szczegółami każdego z nich tj. data przelewu, status (zaksiegowany/odrzucony), kwota

### 2.3. Kluczowe funkcjonalności bankiera
- Widok przelewów wszystkich użytkowników, które oczekują zaksięgowania. Użytkownik ma opcje zaksięgowania bądź odrzucenia (bez podania przyczyny) każdego z nich
- Historia decyzji ze szczegółami każdego z przelewów

// todo use-case diagram

## 3. Wymagania bezpieczeństwa

02-Configuration_and_Deployment_Management_Testing
## Configuration Management

### 1. Secure Defaults
- **Default Security Settings:** Ensure that the application's default configuration settings prioritize security.
- **Remove Unnecessary Features:** Disable or remove any unnecessary services or features that are not required for the application's functionality.

### 2. Configuration Files
- **Access Control:** Protect configuration files to prevent unauthorized access and modifications.
- **Sensitive Information:** Ensure that sensitive information, such as database connection strings or API keys, is not stored in plain text in configuration files.

### 3. Patch Management
- **Regular Updates:** Regularly update all software components to their latest stable versions.
- **Vulnerability Tracking:** Keep track of vulnerabilities in third-party components and apply patches as soon as they are available.

## Deployment Management

### 1. Secure Deployment Process
- **Automated Deployment:** Utilize automated deployment processes to minimize human error.
- **Deployment Checklist:** Maintain a checklist to ensure all security measures are implemented before deployment.

### 2. Environment Segregation
- **Separate Environments:** Maintain separate environments (development, testing, production) and ensure strict access controls for each.
- **Data Segregation:** Use different data sets for development/testing and production environments.

### 3. Backup and Recovery
- **Regular Backups:** Implement regular backup procedures for application data.
- **Recovery Plan:** Develop and test a recovery plan for critical data and system components in case of failure or breach.

### 4. Security Testing in CI/CD Pipeline
- **Automated Security Scans:** Integrate automated security scanning tools into the Continuous Integration/Continuous Deployment (CI/CD) pipeline.
- **Code Analysis:** Utilize static and dynamic code analysis tools to identify potential security issues before deployment.

### 5. Network Security
- **Firewall Configuration:** Configure firewalls to restrict traffic to and from the application to only necessary ports and protocols.
- **Secure Communication:** Ensure secure communication channels for all components of the application, including databases and APIs.


03-Identity_Management_Testing
- **Regular Changes:** Encourage or mandate regular password changes, while preventing the reuse of recent passwords.


04-Authentication_Testing
### 3.1. Secure Authentication
- **Strong Password Policies:** Enforce strong password creation rules for all users.
- **Account Lockout Mechanisms:** Implement account lockout mechanisms after a set number of failed login attempts.
- **Two-Factor Authentication (2FA):** Consider implementing 2FA for added security, especially for bank employee logins.

05-Authorization_Testing
### 2. Access Control
- **Function Level Access Control:** Ensure that users can only access the features relevant to their role.


06-Session_Management_Testing
### 2. Secure Session Management
- **Session Timeout:** Implement automatic session timeouts to prevent unauthorized access.
- **Secure Cookies:** Use secure, HttpOnly, and SameSite attributes for cookies.

07-Input_Validation_Testing

### 3. Input Validation
- **Server-Side Validation:** All user inputs, including transfer amounts and account numbers, must be validated on the server side to prevent injection attacks.

08-Testing_for_Error_Handling
### 4. Error Handling
- **Custom Error Pages:** Implement custom error pages/reponses to prevent leakage of sensitive application or server information.


09-Testing_for_Weak_Cryptography
TLS 1.3
sym AES256
asym RSA 2048 key size
SHA-256 or SHA-3 as hashing functions

10-Business_Logic_Testing
automatic unit and integration tests to verify business logic works properly 


11-Client-side_Testing
automatic e2e testing 


12-API_Testing
automatic backend API testing


preapre bcm and disaster recovery 

Other:
### 3. Data Protection and Privacy
- **Encryption:** Ensure that sensitive data, such as account numbers and transaction details, is encrypted both in transit (TLS) and at rest.
- **Data Minimization:** Collect and retain only the data that is necessary for the application's functionality.

### 1. Money Transfer Security
- **Approval Workflow:** Ensure that all money transfer requests are subject to an approval process by a bank employee.
- **Audit Trails:** Maintain detailed audit logs of all transfer requests, approvals, and rejections.

### 5. Monitoring and Logging
- **Real-Time Monitoring:** Implement real-time monitoring to detect and respond to suspicious activities.
- **Audit Logs:** Maintain logs of all critical actions performed in the application, ensuring the logs are tamper-proof.


## Compliance and Reporting
- **Regular Security Audits:** Conduct regular security audits and penetration testing in line with OWASP recommendations.
- **Incident Response Plan:** Develop and maintain an incident response plan to handle potential security breaches.






