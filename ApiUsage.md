
### Note:
There is no Maven repository for this API yet. You must manually use the JAR file.

### Setup:
1. **Download** the API and place it in the `/libs/` folder.  
   *If the folder doesn't exist, create it.*

2. **Add it as a dependency in `pom.xml`:**
   ```xml
   <dependency>
       <groupId>com.andrei1058.bedwars</groupId>
       <artifactId>deposit-api</artifactId>
       <version>VERSION</version>
       <scope>system</scope>
       <systemPath>${project.basedir}/libs/deposit-api-[Version].jar</systemPath>
   </dependency>
   ```

### Events:
- `PlayerDepositEvent`

### API Usage:
```java
DepositApi depositApi = Bukkit.getServicesManager().getRegistration(DepositApi.class).getProvider();
```  