---
layout: post
title: "IoT is not About Hardware"
date: 2020-08-25
tags: ["aws", "azure", "digital twin", "iot", "mqtt", "rabbitmq", "Thoughts"]
permalink: "/iot-is-not-about-hardware/"
---

When you think about IoT you think about little devices everywhere doing their own thing. From Nest thermostats and Ring doorbells to Honeywell environmental controls and Thales biometrics; you imagine hardware. Sure, there is the "I" part of IoT that conveys some sort of digital aspect, but we imagine the "things" part. But the simple truth of IoT is the hardware is a commodity and the true power in IoT is in the "I" part or the **messaging**.

![IoT messages can inundate us but they are the true power of these sensors
](/assets/2020/08-25-IoT-is-not-About-Hardware/iotmessaging.jpg)

IoT messages are usually HTTP, WebSockets, and MQTT or some derivative of them. [MQTT](https://en.wikipedia.org/wiki/MQTT) is the one that I'm always most interested, but anything works which is what is so great about IoT as a service. MQTT is leveraged greatly by [AWS IoT](https://aws.amazon.com/iot/) and [Azure IoT](https://azure.microsoft.com/en-us/overview/iot/) and both services work so well at messaging that you can use either in replacement of something like [RabbitMQ](https://www.rabbitmq.com/), which my daughter loves because of the rabbit icon. I could write a whole post on MQTT but we'll leave that for another day.

IoT itself is built upon this messaging. That individual hardware devices have UIDs (unique identifiers) that by their very nature allow them to be unique. The packets of information that are sent back and forth between the device and the host are short messages that require no human interaction.

The best part of this is that you don't need to hardware for IoT. Everything that you want to interact with should be an IoT message, no matter if it is an email, data query or text message. Looking at IoT as more than just hardware opens connectivity opportunities that had been much harder in the past.

Digital twins require connectivity to work. A digital twin without messaging is just a hollow shell, it might as well be a PDF or a JPG. But connecting all the infrastructure of the real world up to a digital twin replicates the real world in a virtual environment. Networks collect data and store it in databases all over the place, sometimes these are SQL-based such as Postgres or Oracle and other times they are simple as SQLite or flat file text files. But data should be treated as messages back and forth between clients.

![All I see is IoT messages](/assets/2020/08-25-IoT-is-not-About-Hardware/matrix-code.jpg)

When I look at the world, I see messaging opportunities, how we connect devices between each other. Seeing the world this way allows new ways to bring in data to Digital Twins, think of GIS services being IoT devices, and much easier ways to get more out of your digital investments.
