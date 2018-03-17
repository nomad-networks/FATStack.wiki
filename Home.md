Welcome to the FATStack wiki!

# Developer notes

## The repository

We start with one branch called **dev** and this is the default. Later we will evolve into something like "[A successful branching model](http://nvie.com/posts/a-successful-git-branching-model/)".

## Naming and basic architecture

FATStack (F) consits of four modules. For F to work properly they all must be present and connected to each other. The four modules are:

* DataServer (DS)
* Brain (B)
* Trader (T)
* Shell (S)

The first three are daemon processes, running concurrently possibly on different hardware. Basically they are connected in a linear fashion. The **Data Server (DS)** process collects trade data, stores and serves it to the **Brain (B)**, which converts this trade data into timeframe tensors and processes them in bulk effectively. The **Trader (T)** gets market data and analysis from the Brain, and makes trade orders on the connected exchanges based on them.

The **Shell (S)** is the user interface, this is how the user interact with the system. It connects to the Trader process, and are able to monitor and command the system.
