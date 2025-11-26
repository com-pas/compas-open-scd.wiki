# Introduction

The Subscriber Later Binding plugin is for mapping IEC 61850 GOOSE and SV data attributes between publishers and subscribers.

It has the following features:

* Supports GOOSE and SMV
* Provides fast search with a range of filtering and sort options
* Allows subscriptions from either a publisher or subscriber view
* Will instantiate supervisions
* Will show basic type and common data class on hover
* Supports preferred/pre-configured types to IEC 61850-6 Ed 2.1
* Provides copy-to-clipboard in Markdown format

# Overview

The plugin consists of two views with two columns:

<img width="1745" height="600" alt="grafik" src="https://github.com/user-attachments/assets/61e611ea-527f-4d3d-b06b-91817c3966d2" />

<img width="1745" height="600" alt="grafik" src="https://github.com/user-attachments/assets/dedbba87-43d3-459b-9227-1c427697f1cd" />

At the top of each column there are a number of filter, sorting  or setting options <img width="123" height="27" alt="grafik" src="https://github.com/user-attachments/assets/e71e1342-57c0-45fb-b138-767a4029e70b" />.
These are explained in more detail in [Publisher View](https://github.com/com-pas/compas-open-scd/wiki/Subscriber-%E2%80%90-Later-Binding-(pusbliser-view)) and [Subscriber View](https://github.com/com-pas/compas-open-scd/wiki/Subscriber-%E2%80%90-Later-Binding-(subcriber-view)).

The choice of which view to use depend on user preferences and the task undertaken.
The publisher view allows the user to conceptualize the task based on the information sent from a particular device (and able to be configured from one device to multiple devices) whereas the subscriber view focuses on the received devices.

# Limitations

The plugin is not targeted for IEC 61850 Ed 1 devices and does not currently support mapping of data objects (only data attributes are supported).

# Add On Plugins

This plugin works with several other plugins which provide manufacturer-specific functionality.

- Subscriber LB - NR Electric
- Subscriber LB - Siemens
- Subscriber LB - SEL