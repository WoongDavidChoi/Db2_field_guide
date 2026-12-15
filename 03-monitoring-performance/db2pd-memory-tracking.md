# db2pd memory check

```
db2pd -inst -alldbs -dbptnmem detail -memsets -mempools subpool > db2pd.memory.`date +'%Y-%m-%d-%H.%M.%S'`
```

with apps  
```
db2pd -inst -alldbs -dbptnmem detail -memsets -mempools subpool -app -apinfo > db2pd.memory.app.apinfo.`date +'%Y-%m-%d-%H.%M.%S'`
```
