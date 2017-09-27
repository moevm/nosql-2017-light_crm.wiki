Installation via Package Manager

First add the repository key to apt like this:
```{r, engine='bash', count_lines}
curl -O https://download.arangodb.com/arangodb32/xUbuntu_17.04/Release.key
sudo apt-key add - < Release.key
```
