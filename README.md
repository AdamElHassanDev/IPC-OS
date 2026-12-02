# IPC-OS

A client-server program in C for my Operating Systems course. Clients talk to a server through named pipes (FIFOs), with POSIX semaphores and threads to handle more than one client.

> **Heads up:** this is a university project from back when I was learning to code. The code is very much beginner level, and I left it as it was on purpose. It's here as a record of where I started, not as an example of how I write software today.

There's a lot I'd do differently now: the password is hardcoded, buffers aren't bounds-checked, and the thread handling has races.

## Run it (Linux)

```bash
gcc server.c -o server -lpthread
gcc client.c -o client -lpthread
./server        # in one terminal
./client        # in another
```

## What I learned

Named pipes, semaphores, threads, and how easy it is to get concurrency wrong.
