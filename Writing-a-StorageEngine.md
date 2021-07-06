### Prior reading

Please read through the [README][1] before continuing.

## Create a new repo

[Create a new repository][new repo]. You can set the options to whatever you like (`.gitignore` template should be set to Node, as usual).

![new repo image]

## Clone

Clone your new repo locally to get started.

![clone]

## Initialize npm

When running `npm init`, make sure the **`entry point`** is set to `index.js`. All other options can be set to whatever you like.

![npm init]

## Install the base package

Now, install [@tycrek/ass-storage-engine][ass-storage-engine npm].

![install base package]


## Create an index file

An index file makes it easy to expose your StorageEngine to ass. It should be in your project root directory, named `index.js`. Sample contents are provided below:

```js
const { name: EngineName, version: EngineVersion } = require('./package.json');

module.exports = {
	EngineName,
	EngineVersion,
};
```

Right now, this index file isn't going to do very much because there's no StorageEngine being exported. That brings us to the next step...

## Create your StorageEngine

Make a new file named after your StorageEngine. For consistency, name it using [PascalCase] (for example, `CustomStorageEngine.js`).

```js
/* Required to build a StorageEngine */
const { StorageType, StorageEngine, StorageFunction, StorageFunctionType, StorageFunctionGroup, KeyFoundError, KeyNotFoundError } = require('@tycrek/ass-storage-engine');

/* Optional if using a Database, recommended if using File. This demo will use these. */
const fs = require('fs-extra');
const path = require('path');

/**
 * Optional helper function for data files, recommended if using File
 * Builds a safe path to the data file
 * @returns {String} Path to the data file
 */
function getDataPath() {
	return path.join(process.cwd(), 'my-data.json');
}
```

In the same file, create a **`class`** that `extend`s StorageEngine:

```js
// Step 1: Don't forget to add the creation/connection code for your file type or database engine
// For this demo, we're using the simplest thing possible: an Object.
const DATA = {};

// Step 2: Name your engine class something that easily describes it. For example, a MongoDB engine might be called 'MongoStorageEngine'
class CustomStorageEngine extends StorageEngine {
	constructor() {

		// Step 3:
		// 3.1: Give your engine a short descriptive name
		// 3.2: Give your engine a type, either FILE or DB
		super('JSON-But-Worse', StorageType.FILE, new StorageFunctionGroup(
			new StorageFunction(StorageFunctionType.GET, StorageFunction.NULL), // These will be updated later on in this guide
			new StorageFunction(StorageFunctionType.PUT, StorageFunction.NULL),
			new StorageFunction(StorageFunctionType.DEL, StorageFunction.NULL),
			new StorageFunction(StorageFunctionType.HAS, StorageFunction.NULL)
		));

		// Step 4:
		// 4.1: Load your data (reading from a file or pulling from a database)
		if (fs.existsSync(getDataPath())) {
			let json = fs.readJsonSync(getDataPath());
			Object.entries(json).forEach(([resourceId, resourceData]) => {
				DATA[resourceId] = resourceData;
			});
		}
		// 4.2: Create the datasource if it doesn't exist (for example, databases may create a new table)
		else {
			fs.ensureFileSync(getDataPath());
			fs.writeJsonSync(getDataPath(), DATA, { spaces: 4 });
		}
	}

	// Step 5: Implement the size property
	// This will let other files use 'data.size' to get the number of items stored by the engine.
	// For example, databases might return a count of how many rows are in a table.
	get size() {
		return Object.keys(DATA).length;
	}


	// Step 6: Add any additional functions you want
	// You can add anything else you might want to run with your StorageEngine.
	// This is primarily useful for writing functions to use with your custom
	// frontend, but can also be used in modified ass source code.
}

// Step 7: Export your StorageEngine so ass can use it
module.exports = CustomStorageEngine;
```

Finally, edit `index.js` to import & export your StorageEngine:

```js
const { name: EngineName, version: EngineVersion } = require('./package.json');
const CustomStorageEngine = require('./CustomStorageEngine');

module.exports = {
	EngineName,
	EngineVersion,
	CustomStorageEngine
};
```

## Add your StorageEngine to ass

To test locally, `package.json` accepts local package paths. For example (in ass `package.json`):

![local package]

Make sure you run `npm i` after adding your local package.

Next, edit [`data.js`][data js] and replace the default StorageEngine with your own:

```js
//const { JsonStorageEngine } = require('@tycrek/ass-storage-engine');
const { CustomStorageEngine } = require('custom-storage-engine');

//const data = new JsonStorageEngine();
const data = new CustomStorageEngine();

module.exports = data;
```

You should now be able to run ass. If it this process was successful, you should see your engine name printed in logs:

![name in logs]

In the case of this demo, we also got a new file created in our ass project root: `my-data.json`.

## Writing the functions

This section is coming soon.



[1]: https://github.com/tycrek/ass#storageengines
[new repo]: https://github.com/new
[new repo image]: https://ass.rip/ekwWWPzP0j4v/direct
[clone]: https://ass.rip/sH8WZs60049P/direct
[npm init]: https://ass.rip/eYo77uBLVxnK/direct
[install base package]: https://ass.rip/i99uaHYw4FJv/direct
[ass-storage-engine npm]: https://www.npmjs.com/package/@tycrek/ass-storage-engine
[PascalCase]: https://techterms.com/definition/pascalcase
[data js]: https://github.com/tycrek/ass/blob/master/data.js
[local package]: https://ass.rip/4dnqMxYYGUcn/direct
[name in logs]: https://ass.rip/E9S0ignqjxm2/direct