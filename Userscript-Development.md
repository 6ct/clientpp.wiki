# TODO:

- Organize userscripts in devtools by sourcemap/sourceurl creating a folder named `Userscripts` (`userscripts://this.js`)
- Import userscripts instead of evaling
- Implement future format

# Tampermonkey scripts

Scripts containing `// ==UserScript==` will be treated as game-only legacy IDKR scripts.

# Legacy IDKR scripts

Support for legacy IDKR scripts are supported.

```js
'use strict';

exports.locations = ['game' /* 'all', 'social', 'editor' */];
exports.run = () => {
	alert('Hi');
};
```

# Future userscript format

> ⚠ These APIs and features are not implemented and may change. Once they are, expect many bugs. 

## JSON Metadata

- First occurance of `const metadata = {...};` is used
- End metadata object with semicolon
- Can be anywhere, preferably after `'use strict';`

```js
'use strict';

const metadata = {
	"name": "Userscript",
	"author": "John Doe",
	"description": "A mockup script",
	"version": 0.1,
	"locations": ["game"],
	"features": {
		"block_hosts": [
			"domain.com"
		],
		"command_line": [
			"--allow-running-insecure-content"
		],
		"gui": {
			"Work": {
				"Will alert?": {
					"type": "boolean",
					"walk": "will_alert"
					"change": "will_alert_change",
				},
			},
		},
		"config": {
			"will_alert": true
		},
	},
};

// destructure
const { config, gui } = metadata.features;

if(config.will_alert){
	console.log('Will alert on GUI update');
}

// 1, may expose too much
gui['Work']['Will alert?'].on('change', (value, init) => {
	if(value && init)alert('Updated. Hi');
	else alert('Changed will alert to: ' + value);
});

// 2
export function will_alert_change(value, init){
	if(value && init)alert('Updated. Hi');
	else alert('Changed will alert to: ' + value);
}

```

### Config

- ~~Read only from script, only~~ writable by the GUI
- A proxy, setting keys will save the config
- `features.config` is a getter and will update
- Script author will be used as the key in config->userscripts

The above mockup will result in `config.json` looking like:
```json
{
	"userscripts": {
		"John Doe": {
			"will_alert": true
		},
	},
}
```

### Features

- `block_hosts`: An array of strings containing hosts to block. Due to these being set on runtime, there are no conditions.
- `command_line`: An array of command-line flags. Due to these being set on runtime, there are no conditions.
- `gui`: An object organized by gui: category -> controls: label -> data