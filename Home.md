<a href="https://nodered.org/" target="_blank">Node-RED</a> UI Widget Humidity node (Virtual Tree) for <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a>. Easy to use for display humidity data (Virtual Tree) on Node-RED Dashboard.



### Getting Started
1. First, install <a href="https://nodered.org/docs/getting-started/local" target="_blank">Node-RED</a> by follow Node-RED installation guideline.

2. Install <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a> by follow Node-RED Dashboard installation guideline.

3. Install this package at user data directory `~/.node-red`

```
npm install @studiobox/node-red-contrib-ui-widget-humidity-tree
```

4. Start Node-RED 

```
node-red
```

### Dashboard Example

![example-thermometer](https://user-images.githubusercontent.com/43282496/161102321-09b2e6f7-9550-4e2e-b0ed-f0b92f146525.png)

### Usage

#### Add UI Widget Thermometer Node

![usage-add-node](https://user-images.githubusercontent.com/43282496/161119076-7ac9be29-ac26-48b4-b944-f9169d3bd1c3.png)

#### Node Settings

![humidity-tree-widget-settings](https://user-images.githubusercontent.com/43282496/159228748-7e3b6e1c-35af-4cb5-91b2-7e103588cb70.png)

#### Widget Display

![humidity-tree-widget](https://user-images.githubusercontent.com/43282496/159228823-743d5618-9f22-4c62-85b1-4b761916c811.png)

#### Description

* No. `1` : Title - Thermometer's title
* No. `2` : Top Area Color - Thermometer's mercury color at top area
* No. `3` : Middle Area Color - Thermometer's mercury color at middle area
* No. `4` : Bottom Area Color - Thermometer's mercury color at bottom area
* No. `5` : Min. Temperature - Mininum temperature of thermometer for display
* No. `6` : Max. Temperature - Maxinum temperature of thermometer for display
* No. `7` : Unit - Unit for display, includes °C and °F
* No. `8` : Scale - Thermometer size for display, includes 'normal' and 'small'

### API Input
Using `msg` object.

| Property     | Mandatory   | Type      | Description |
| ------------ |:-----------:|:---------:| ----------- |
| payload      | Yes         | `Integer` | Temperature value for display on thermometer |

*Remark*

*If payload has value more than Max. Temperature settings, result thermometer mercury height at 100%.And if payload has value less than Mix. Temperature settings, result thermometer mercury height at 0%.*

### Usage Examples

After install, see usage examples at Node-RED Import menu. Examples at `@studiobox/node-red-contrib-ui-widget-humidity-tree`.

### Change Logs

[See change logs detail](./Change-Logs)