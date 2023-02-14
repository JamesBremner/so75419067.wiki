# Input 

## format

The first line specifies the calculation required.  It must contain

`format paths`


## Links
| Column | Description |
|---|---|
1 | l for link
2 | src node name
3 | dst node name

## start
| Column | Description |
|---|---|
1 | s
2 | starting node name


## end
| Column | Description |
|---|---|
1 | t
2 | node name

## Covered nodes
| Column | Description |
|---|---|
1 | c
2 | node name

## Example

```
format paths
l 1 2
l 2 3
l 1 4
l 4 3
s 1
t 3
c 2
c 4



```

# Algorithm

Finds path using the Dijkstra algorithm.  https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm




