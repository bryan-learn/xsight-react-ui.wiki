## Technical Specification

### Overview

Xsight-react-ui contains a Node.js application for the back-end and a HTML5/Javascript application for the front-end. The purpose of this software is to interface with an InfluxDB database storing specific networking and TCP statistics, and to provide a user-friendly why to visually navigate that data. There is emphasis on making poor network performance apparent with visual clues.

### Outline

- Back-end
- Front-end
    - Platform
        - Web based
        - Framework?
    - Style
        - Geographic Map
        - Logical Map
        - Both?
    - Density
        - How to show the paths without having hundreds of flows 
        - Still have the ability to mark a path as having bad flows
        - Then have the ability to focus on the problem flow
    - Interface elements
        - Map
        - Arcs/paths
        - Detail pop up?
            - bw
            - loss
            - errors
            - etc
        - Raw data screen
        - Listener management?
            - Instruct a listener to increase poll frequency
        - ACK a flow
            - Need to be able to say that a flow has been seen but no action will be taken
        - Generate a ticket from a marked flow
