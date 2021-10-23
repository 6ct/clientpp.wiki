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

# Script not loading?

- Make sure your metadata is valid JSON (not javascript aside from comments)
- Check error and warning logs

# Chief UserScript

> ⚠ These APIs and features are not implemented and may change. Once they are, expect many bugs. 

## JSON Metadata

- First occurance of `const metadata = {...};` is used
- End metadata object with semicolon
- Can be anywhere, preferably after `'use strict';`

```js
'use strict';

const metadata = {
	// Despite being valid JS syntax, this is parsed as JSON with comments
	"name": "Userscript",
	"author": "John Doe",
	"description": "A mockup script",
	"version": 0.1,
	"locations": ["game"],
	"features": {
		"block_hosts": [
			"domain.com"
		],
		// Command line flags take effect when the client launches
		"command_line": [
			"--allow-running-insecure-content"
		],
		"gui": {
			"Work": {
				"Will alert?": {
					"type": "boolean",
					"walk": "will_alert",
					// Refers to an exported function
					"change": "will_alert_change"
				}
			}
		},
		"libs": {
			// Import the Utils library
			"utils": true
		},
		"config": {
			"will_alert": true
		}
	}
};

// destructure
const { config, gui, libs } = metadata.features;

libs.utils.add_ele('style', () => document.head, {
	textContent: '* { color: red !IMPORTANT; }',
});

if(config.will_alert){
	console.log('Will alert on GUI update');
}

export function will_alert_change(value, init){
	if(value && init)alert('Updated. Hi');
	else alert('Changed will alert to: ' + value);
}
```

### Features

- `block_hosts`: An array of strings containing hosts to block. Due to these being set on runtime, there are no conditions.
- `command_line`: An array of command-line flags. Due to these being set on runtime, there are no conditions.
- `gui`: An object organized by gui: category -> controls: label -> data