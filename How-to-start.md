### Installation via Package Manager

### Packages for Ubuntu 17.04:

First add the repository key to apt like this:

```{r, engine='bash', count_lines}
curl -O https://download.arangodb.com/arangodb32/xUbuntu_17.04/Release.key
sudo apt-key add - < Release.key
```
Use apt-get to install arangodb:
```{r, engine='bash', count_lines}
echo 'deb https://download.arangodb.com/arangodb32/xUbuntu_17.04/ /' | sudo tee /etc/apt/sources.list.d/arangodb.list
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install arangodb3=3.2.4
```

### Packages for Ubuntu 16.04:

First add the repository key to apt like this:

```{r, engine='bash', count_lines}
curl -O https://download.arangodb.com/arangodb32/xUbuntu_16.04/Release.key
sudo apt-key add - < Release.key
```
Use apt-get to install arangodb:

```{r, engine='bash', count_lines}
echo 'deb https://download.arangodb.com/arangodb32/xUbuntu_16.04/ /' | sudo tee /etc/apt/sources.list.d/arangodb.list
sudo apt-get install apt-transport-https
sudo apt-get update
sudo apt-get install arangodb3=3.2.4
```

### Packages for Ubuntu 14.04:
Use actual system version, u outdated bastard

### ArangoShell:
Run ArangoShell:

```{r, engine='bash', count_lines}
arangosh
```

Create new user:
```{r, engine='bash', count_lines}
require("@arangodb/users").save("user", "password");
```
Grant permissions for "_system" database (root):
```{r, engine='bash', count_lines}
require("@arangodb/users").grantDatabase("user", "_system", "rw");
```
### Maven dependencies:
```{r, engine='xml', count_lines}
        <dependency>
            <groupId>com.arangodb</groupId>
            <artifactId>arangodb-java-driver</artifactId>
            <version>4.2.2</version>
        </dependency>
```
### Database entry:
Initialize builder with your credentials:
```{r, engine='kotlin', count_lines}
var arangoDB = ArangoDB.Builder().user("foo").password("bar").build();
```