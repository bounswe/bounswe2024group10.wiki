# 1. Account
### 1.1. Registeration
```mermaid
sequenceDiagram
    actor User
    User->>AccountChecker: register(userName,eMail,password)
    activate AccountChecker
    AccountChecker->>Database: isValidRegister(userName,eMail, password)
    activate Database
    alt userName/eMail is used
    Database --)AccountChecker: false
    AccountChecker --)User: false
    else credentials are available
    Database --)AccountChecker: true
    deactivate Database
    AccountChecker--) User: true
    deactivate AccountChecker
    end
```
### 1.2. Login
```mermaid
sequenceDiagram
    actor User
    User->>AccountChecker: login(userName,password)
    activate AccountChecker
    AccountChecker->>Database: isValidLogin(userName, password)
    activate Database
    alt invalid userName/password
    Database --)AccountChecker: false
    AccountChecker --)User: false
    else valid userName and password
    Database --)AccountChecker: true
    deactivate Database
    AccountChecker--) User: true
    deactivate AccountChecker
    end
```
# 2. Post