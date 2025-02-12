> Note: For now there is no maven repo for this api you have to manualy use the jar file

- 1- Download and place the api in `/libs/` folder 
> If you don't have it create it
- 2- Use it as as a dependency in `pom.xml`:
- - ```xml 
        <dependency>
            <groupId>com.andrei1058.bedwars</groupId>
            <artifactId>deposit-api</artifactId>
            <version>VERSION</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/libs/deposit-api-<Version>.jar</systemPath>
        </dependency>

**Events:**

 - PlayerDepositEvent

**api:**
```java
DepositApi depositApi = Bukkit.getServicesManager().getRegistration(DepositApi.class).getProvider();
