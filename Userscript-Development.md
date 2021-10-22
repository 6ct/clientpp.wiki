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

# Future userscript format:

> ⚠ These APIs and features are not implemented. Once they are, expect many bugs. 

## JSON Metadata

- First occurance of `const metadata = {...}` is used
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
		"blockhosts": [
			"domain.com"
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
	},
	"config": {
		"will_alert": true
	}
};


// 1, may expose too much
metadata.features.gui['Work']['Will alert?'].on('change', (value, init) => {
	if(init)alert('Hi');
	else alert('Changed will alert to: ' + value);
});

// 2
export function will_alert_change(value, init){
	if(init)alert('Hi');
	else alert('Changed will alert to: ' + value);
}

```

### Config

- Read only from script, only writable by the GUI
- `metadata.config` is a getter and will update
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

- `blockhosts`: An array of strings containing hosts to block
- `gui`: An object organized by gui: category -> controls: label -> data