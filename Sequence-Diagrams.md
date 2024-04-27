# 1. Account
### 1.1. Registeration
```mermaid
sequenceDiagram
    actor User
    User->> Interface: <<Enters registeration information>>
    activate Interface
    Interface ->>System: register(userName,eMail,password)
    activate System
    System->>Database: isValidRegister(userName,eMail, password)
    activate Database
    alt userName/eMail is used
    Database --)System: failure
    System --)Interface: failure
    Interface --)User: <<Display error message>>
    else credentials are available
    Database --)System: success
    deactivate Database
    System --)Interface: success
    deactivate System
    Interface --)User: <<Display successful registration message>>
    deactivate Interface
    
    end
```
### 1.2. Login
```mermaid
sequenceDiagram
    actor User
    User->> Interface: <<Enters login information>>
    activate Interface
    Interface ->>System: login(userName,password)
    activate System
    System->>Database: isValidLogin(userName,password)
    activate Database
    alt wrong username/password
    Database --)System: failure
    System --)Interface: failure
    Interface --)User: <<Display error message>>
    else username password match
    Database --)System: success
    deactivate Database
    System --)Interface: success
    deactivate System
    Interface --)User: <<Display successful login message>>
    deactivate Interface
    
    end
```
### 1.3. Follow User
```mermaid
sequenceDiagram
    actor User
    User->> Interface: <<Try to follow a user>>
    activate Interface
    Interface ->>System: follow(user,user)
    activate System
    System->>Database: insert_follow(user,user)
    activate Database
    alt error
    Database --)System: failure
    System --)Interface: failure
    Interface --)User: <<Display error message>>
    else successful
    Database --)System: success
    deactivate Database
    System --)Interface: success
    deactivate System 
    Interface --)User: <<Display successful follow message>>
    deactivate Interface
    
    end
```
### 1.4. Unfollow User
```mermaid
sequenceDiagram
    actor User
    User->> Interface: <<Try to unfollow a user>>
    activate Interface
    Interface ->>System: unfollow(user,user)
    activate System
    System->>Database: insert_unfollow(user,user)
    activate Database
    alt error
    Database --)System: failure
    System --)Interface: failure
    Interface --)User: <<Display error message>>
    else successful
    Database --)System: success
    deactivate Database
    System --)Interface: success
    deactivate System 
    Interface --)User: <<Display successful unfollow message>>
    deactivate Interface
    end
```
# 2. Post
```mermaid
sequenceDiagram
    actor User
    User ->>Interface: <<Create post request>>
    activate Interface
    Interface ->> System: createPost(picture,location,tags,date,animalName)
    activate System
    System ->> Database: addPost(post)
    activate Database
    alt successful
    

```