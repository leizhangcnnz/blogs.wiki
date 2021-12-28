### Check ports in Linux
* opening ports
```
sudo lsof -i -P -n | grep LISTEN
```
* check a specific port
```
sudo lsof -i:7082
```
* git branch without pager, or no "(END)" and pressing "q"
```
git config --global pager.branch false
```