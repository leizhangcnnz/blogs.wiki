### Check ports in Linux
* opening ports
```
sudo lsof -i -P -n | grep LISTEN
```
* check a specific port
```
sudo lsof -i:7082
```
