# BeliefSystem

## Inputs

### Current Implementation

Mailbox containing a tuple (craft state, radio data, time stamp)

### Future Implementation

Queue containing optimized tuples of (craft state, radio data, time stamp)

## Operations

* Maintains Kalman filters for calculating possible beacon locations

# Core

## Operations

* Initializes other processes, IPC data structures 

* Re-starts other processes on failure

# Aggregator (a.k.a Messenger)

## Inputs

* Queue of vehicle state objects

* Queue of radio data objects

## Operations

* Aggregates craft state and radio data for Belief System

## Outputs

* Writes to mailbox used as BeliefSystem's input