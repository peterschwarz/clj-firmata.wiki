# Serial

Use this to connect to boards over a serial connection:

``` clojure
(def board (open-serial-board :auto-detect))
```

# Networked Board

Use this to connect to boards which will accept commands directly over a TCP/IP connection:

``` clojure
(def board (open-network-board "192.168.0.10" 3000))
```

# Network Board Server

Use this for boards which will contact a server to receive commands over a TCP/IP connection:

``` clojure
(def server (create-network-board-server 3000 (fn[board] 
   ; do something with the board
)))
```

To shutdown the server, in Clojure or Clojurescript (a rare case where they have a similar API):

``` clojure
(.close server) ; though, in cljs, a callback could also be passed here
```
