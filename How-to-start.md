Installation via Package Manager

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