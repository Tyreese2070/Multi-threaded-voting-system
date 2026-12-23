# Multi-threaded Voting System

A client and server voting application in Java. The server handles many clients at once over TCP sockets, counts their votes safely and logs every request.

```text
$ java Client list
rabbit has 0 votes
squirrel has 0 votes

$ java Client vote rabbit
Incremented the number of votes for rabbit

$ java Client list
rabbit has 1 votes
squirrel has 0 votes
```

## How it works

- The server listens on port 7777 and gives each connection to a fixed pool of 30 threads.
- Vote counts are shared between threads, so access to them is `synchronized` and no vote is lost.
- Each client sends one command, prints the reply and disconnects.
- Votes are kept in memory, so they reset when the server stops.

## Run it

You need a Java JDK. Last tested with Java 21.

**1. Compile**

```bash
git clone https://github.com/Tyreese2070/Multi-threaded-voting-system.git
cd Multi-threaded-voting-system/cwk/server
javac *.java
cd ../client
javac *.java
```

**2. Start the server** from `cwk/server`, with two or more options to vote for:

```bash
java Server rabbit squirrel
```

**3. Use the client** from `cwk/client` in a second terminal:

| Command | What it does |
|---|---|
| `java Client list` | Shows the votes for each option |
| `java Client vote rabbit` | Adds a vote for `rabbit` |

Option names are case sensitive, so `Rabbit` is not the same as `rabbit`. Press Ctrl+C to stop the server.

## Log file

The server writes each request to `log.txt` in `cwk/server` as `date|time|client address|request`. The file is cleared each time the server starts.

```text
13-6-2025|19:47:44|/127.0.0.1|vote rabbit
```

## Limits

- The client always connects to `localhost`, so both programs must run on the same computer.
- Nothing stops one person voting more than once.
- `java Client vote` without an option causes an error on the server and the client gets no reply. The server keeps running for other clients.

## Code

| File | Purpose |
|---|---|
| `cwk/server/Server.java` | Opens the port and hands connections to the thread pool |
| `cwk/server/ClientHandler.java` | Processes one client's request and logs it |
| `cwk/client/Client.java` | Sends a command and prints the reply |

## Licence

All rights reserved. The code is public to view, not open source. See [LICENSE](LICENSE).
