This page explains how to create your own schedules for your **AthenaBot plugin**.

---

## 1. Setting up the Schedule File
1. Copy the schedule template
```js
const scheduledTask = require('../../../../main/discord/core/schedule/schedule.js');

module.exports = class loop extends scheduledTask {
	constructor(heart) {
		super(heart, 'loop', { repeat: true, interval: 60000 });
	}

	execute() {
		this.heart.core.console.log(this.heart.core.console.type.log, '60 seconds have passed since the last time :-:');
	}
};
```

2. Create a new schedule file within your `/plugins/<plugin_name>/src/schedules/` directory.
3. The name of the file must follow this format: `<schedule_name>.js`.

### Parameters
* **<:loop:>:** A unique identifier for the schedule.
* **repeat:** Defines whether the file should be executed repeatedly every `<interval>` milliseconds, or only once after `<interval>` milliseconds.  
* **intervall:** The time in milliseconds between each execution.  

ㅤ


## 2. Schedule Response