![humid-title](https://user-images.githubusercontent.com/43282496/161121171-f6dd58ee-1cf3-44f4-aa72-144761b4f593.png)

<a href="https://nodered.org/" target="_blank">Node-RED</a> UI Widget Humidity node (Virtual Tree) for <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a>. Easy to use for display humidity data (Virtual Tree) on Node-RED Dashboard.

![palette-node](https://user-images.githubusercontent.com/43282496/161121431-86a44b67-ba69-4e71-8c80-6d193250e30e.png)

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

![example-humid-tree](https://user-images.githubusercontent.com/43282496/161120629-e41cff6f-b1b0-4094-a2df-85658a40a237.png)

### Usage

#### Add UI Widget Thermometer Node

![usage-add-node](https://user-images.githubusercontent.com/43282496/161119076-7ac9be29-ac26-48b4-b944-f9169d3bd1c3.png)

#### Node Settings

![humidity-tree-widget-settings](https://user-images.githubusercontent.com/43282496/159228748-7e3b6e1c-35af-4cb5-91b2-7e103588cb70.png)

#### Widget Display

![humidity-tree-widget](https://user-images.githubusercontent.com/43282496/159228823-743d5618-9f22-4c62-85b1-4b761916c811.png)

#### Description

* No. `1` : Title - Humidity-Tree widget title
* No. `2` : Humidity Color at 100% - The color displayed when the humidity value is nearly 100%
* No. `3` : Humidity Color at 0% - The color displayed when the humidity value is nearly 0%

### API Input
Using `msg` object.

| Property     | Mandatory   | Type      | Description |
| ------------ |:-----------:|:---------:| ----------- |
| payload      | Yes         | `Integer` | Humidity value for display on virtual tree widget |

*Remark*

*The color displayed depends on the percentage of humidity between 0% and 100%. Therefore, if the current value is close to the previous value, the color will not seem to change much. Moreover, the duration of the color change is 1.5 seconds.*

### Usage Examples

After install, see usage examples at Node-RED Import menu. Examples at `@studiobox/node-red-contrib-ui-widget-humidity-tree`.

### Change Logs

[See change logs detail](./Change-Logs)