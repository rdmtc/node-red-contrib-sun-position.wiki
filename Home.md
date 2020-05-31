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

  - [Installation](setup-installation)
  - [General](#general-main)
    - [Saving resources](#saving-resources)
    - [second based accuracy](#second-based-accuracy)
  - [base functions for all (or the most of the nodes)](#base-functions-for-all-or-the-most-of-the-nodes)
  - [Implemented Nodes](#implemented-nodes)
    - [sun-position](#sun-position)
      - [sun-position - Node settings](#sun-position---node-settings)
      - [sun-position - Node Input](#sun-position---node-input)
      - [sun-position - Node Output](#sun-position---node-output)
    - [moon-position](#moon-position)
      - [moon-position - Node settings](#moon-position---node-settings)
      - [moon-position - Node Input](#moon-position---node-input)
      - [moon-position - Node Output](#moon-position---node-output)
    - [time-inject](#time-inject)
      - [time-inject - Node settings](#time-inject---node-settings)
      - [time-inject - Node Input](#time-inject---node-input)
      - [time-inject - Node Output](#time-inject---node-output)
      - [time-inject - Node Status](#time-inject---node-status)
    - [within-time](#within-time)
      - [within-time - Node settings](#within-time---node-settings)
    - [time-comp](#time-comp)
      - [time-comp - Node settings](#time-comp---node-settings)
    - [time-span](#time-span)
      - [time-span - Node settings](#time-span---node-settings)
    - [blind-control](#blind-control)
    - [clock-timer](#clock-timer)
  - [CHANGELOG](#changelog)
  - [TODO](#todo)
  - [Support, Bugs and Feedback](#support-bugs-and-feedback)
  - [LICENSE](#license)
  - [Other](#other)

## Preconditions

These nodes need at least NodeJS Version __8.0__ and Node-Red with Version __1.0__! Any early Version of Node-Red will not work!


