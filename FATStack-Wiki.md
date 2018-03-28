Welcome to the FATStack wiki!

# Developer notes

## The repository

We start with one branch called **dev** and this is the default. Later we will evolve into something like "[A successful branching model](http://nvie.com/posts/a-successful-git-branching-model/)".

## Dependencies

Since the software is in a very early stage of developement dependencies can change frequently.

### Python >= 3.6

We use 3.6 asyncio syntax.

### Pandas

    $ pip install pandas

### Krakenex (to be removed)

    $ pip install krakenex

We will implement our own API handlers as soon as possible.

### PostgreSQL >= 10

Probably works with earlier versions too, but not tested.

### asyncpg

    $ pip install asyncpg

## Naming and basic architecture

FATStack (F) consits of four modules. For F to work properly they all must be present and connected to each other. The four modules are:

* Collector (C)
* Brain (B)
* Trader (T)
* Shell (S)

The first three are daemon processes, running concurrently possibly on different hardware. Basically they are connected in a linear fashion. The **Collector (C)** process collects trade data, stores and serves it to the **Brain (B)**, which converts this trade data into timeframe tensors and processes them in bulk effectively. The **Trader (T)** gets market data and analysis from the Brain, and makes trade orders on the connected exchanges based on them.

The **Shell (S)** is the user interface, this is how the user interact with the system. It connects to the Trader process, and are able to monitor and command the system.

## Versioning

Development revision numbers are even while relase revision numbers are odd. So v0.0.0 is a dev version, and v0.0.1 will be the first released verison.