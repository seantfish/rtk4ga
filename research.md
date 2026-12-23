# Research

## The Current State of RTK/PPK in Georgia

*Last updated December 2026. This section is a work in progress.*

There are several options for RTK/PPK in Georgia as of today.

### NOAA CORS Network (NCN)

The NOAA CORS Network in Georgia has 12 operational stations. 

### Existing Networks

#### RTK2GO

[RTK2GO](http://rtk2go.com/) is a free-to-use and community-driven network of NTRIP casters. As of November 2026, the network had <span class="img-tooltip" tabindex="0">4 active stations in Georgia<span class="img-tooltip-box"><img src="assets/ntrip-list_rtk2go_map.webp" alt="RTK2GO active stations map in Georgia" /><span class="img-tooltip-caption">RTK2GO coverage map in Georgia</span></span></span><sup>[[2]](#fn-2)</sup>.

#### EarthScope Consortium

The EarthScope Constortium provides GNSS casters which are free for research and noncommercial use. The EarthScope network is dense on the west coast of the US, but only has one node in Georgia in Upson County.<sup>[[3]](#fn-3)</sup>

#### GEODNET

[GEODNET](https://geodnet.com/) is a cryptocurrency-driven GNSS correction network that has worldwide presence. It is a paid service starting at $40/month and has decent coverage in Georgia.

#### eGPS Solutions

[eGPS Solutions](https://egps.net) is a local provider of GNSS corrections in Georgia with state-wide coverage. It is a paid service offering subscription tiers ranging from $150-225/month. 


## Implementation

### Scoping

The goal of this project is to promote the development of a RTK/PPK network in Georgia that is:
1. Open and accessible to the public with no cost to users
2. Useful for improving the accuracy of geospatial data collection
3. Resilient to individual and organizational changes

In order to achieve these goals, the scope of this project needs to be constrained. 

In order to keep costs down, the network needs to be built with minimal operational costs. This means avoiding costs associated with land, power, network connection, and maintenance. This also means avoiding costs for certification, which means this network will not be suitable for regulated and legal uses such as land surveying and construction. It is also desirable to keep overhead and development costs low, so the network is planned to leverage existing RTK/PPK infrastructure.

The network's targetted use cases are those that require high accuracy positioning but cannot afford commercial offerings. This may include hobbyist work, educational purposes, research projects, and startups, small businesses, and agriculture.

In order to make the network resilient, the plan is for this project to build an initial core network to promote wider adoption and community engagement. The core network would drive adoption and investment, expanding the network. In the case the initial nodes were to go offline, the network would remain.

### Implementation Plan

#### Centipede-RTK

The [Centipede-RTK](https://www.centipede-rtk.org/) project was developed by INRAE in France and now maintained by a non-profit organization. It has notably dense coverage in France and Hungary, but limited coverage in the US. 

The Centipede-RTK project offers free access for educational and research as well as commercial use. The project also notably provides guides for assembling RTK base stations and has implemented quality control measures.

Given the strong background and ongoing support, Centipede-RTK is the strongest candidate for the core of this project.

