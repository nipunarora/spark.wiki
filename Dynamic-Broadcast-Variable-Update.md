Table of Contents
=====
* [Introduction](#introduction)

<a name="introduction"/>

Introduction
====

In this document we describe the design of broadcast model update

# Use case

Our use-case is centered around log analysis problem where we are generating models from log sources. The analysis is divided into two stages
 
# Design

## Broadcast variables how does it work?

When a broadcast variable is added at the driver

`var b = ssc.sparkContext.broadcast(i)`

* Internally, spark creates a block of memory at the driver node where each broadcast variable is stored with a spark defined id.
* 

# Code Level Changes