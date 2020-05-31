Welcome to the node-red-contrib-sun-position wiki!

# node-red-contrib-sun-position for NodeRED


This is a ultimate (Swiss-Army-Knife) Node-Red Timer based flow control with dusk, dawn (and variations) and much more.
Additional you can get sun and moon position or to control a flow by sun or moon position. It is ideal for usage of control smart home, but also for all other time based flow control.
There is also a roller [blind control](blind_control.md) node and a [clock timer](clock_timer.md) node. The [blind control](blind_control.md) node can determine the position of the roller shutter by time or position of the sun. The [timer](clock_timer.md) can send different payloads depending on the time.

![nodes](https://user-images.githubusercontent.com/12692680/70033601-19d46a00-15b0-11ea-9e36-a7843e20ff85.png)

## Information on Version changes

If a Node has a warning sign on the label like this one:
![warning sign](https://user-images.githubusercontent.com/12692680/81336350-7977f980-90a9-11ea-8d14-fa412b83fe45.png)
This is not an error, it hides only that the node needs to be opened, saved and deployed to fix the label.


## Table of contents

General
  - [Home](Home)
  - [Information on Version changes](Home#information-on-version-changes)
  - [Installation and Preconditions](Installation)
  - [Saving resources](Home#saving-resources)
  - [second based accuracy](Home#second-based-accuracy)

[base functions for all (or the most of the nodes)](base-functions-for-all-or-the-most-of-the-nodes)

Implemented Nodes
  - [sun-position](node-sun-position)
  - [moon-position](node-moon-position)
  - [time-inject](node-time-inject)
  - [within-time](node-within-time)
  - [time-comp](node-time-comp)
  - [time-span](node-time-span)
  - [blind-control](#blind-control)
  - [clock-timer](#clock-timer)

[CHANGELOG](https://github.com/rdmtc/node-red-contrib-sun-position/blob/master/CHANGELOG.md)


## General

### Saving resources

The nodes are designed to do not calculate time events with every arriving message or with an interval every x time. This is to be able to handle a huge amount of messages also on even on computers with low resources.

### second based accuracy

The nodes are designed to be accurate to seconds. This means it was designed to turn on/off at exact given second. Other timers often work using intervals where they check your schedule only once a minute or even less. This means when you want something to come on at 08:00am, it may actually not come on until 30 seconds later. This nodes does not have this problem, it will come on at exactly 08:00:00am.
