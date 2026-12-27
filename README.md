# Logic Circuit Simulator

A logic circuit simulator made with [p5.js library](https://github.com/processing/p5.js), useful for educational use. It can be used to simulate combinational and sequential circuits.

## 🍴 A very nice forked repository

A fork of this project with additional features and improvements can be found [here](https://github.com/jppellet/Logic-Circuit-Simulator). I would like to thank the developer of the fork, [jppellet](https://github.com/jppellet), for his contributions.

## Demo live

A live version is available [here](https://drendog.github.io/Logic-Circuit-Simulator/).

## Usage

### Quick start: an AND circuit

1. Open the live demo. In Edit mode, select the logic input icon (the first circle in the sidebar) and click the canvas to place it. Repeat to add a second input.
2. Select the AND gate and place it on the canvas. Then select the logic output icon (the second circle) and place an output.
3. Click an input's output pin, then click one of the AND gate's input pins to connect them. Repeat for the other input. Connect the AND gate's output pin to the logic output's input pin in the same way.
4. Double-click each logic input to toggle between 0 and 1. The AND output is 1 only when both inputs are 1.

### Demo

![demo gif animation](demo.gif)

## Set up for offline work

### Prerequisites

* [Nodejs](https://nodejs.org) or some local web server ([more info](https://github.com/processing/p5.js/wiki/Local-server))
* git

```bash
sudo apt-get install git
```

### Clone the repository

```bash
git clone https://github.com/drendog/Logic-Circuit-Simulator.git
```

### Serve it on local

```bash
cd Logic-Circuit-Simulator
npx serve
```

## :book: Reference book

Hamacher, C., Vranesic, Z., Zaky, S., & Manjikian, N. (2011). Appendix A. In *Computer Organization and Embedded Systems* (6th ed., p. 465). McGraw-Hill Education.

## 🤝 Contributing

Contributions, issues and feature requests are welcome.

## :wrench: TODO

Code documentation and everything.

## Author

👤 **[drendog](https://github.com/drendog)**

## License

[MIT](https://choosealicense.com/licenses/mit/)
