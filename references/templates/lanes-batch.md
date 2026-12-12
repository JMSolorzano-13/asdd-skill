# templates/lanes-batch.md — body of `save feature lanes/<batch>`. Owner @director (coordinator only).
```
batch: <id> | base: <branch> | mode: parallel|seq | isolation: subagent|session|restart | status: planned|running|merged
epics: <id1>,<id2>,...
pairs: <a|b: INDEPENDENT|DEP a→b|SERIALIZE — why>
waves: W1[a,b] W2[c]
merge-order: <ids>
rt-offsets: <id: port+100, db _id>
```
