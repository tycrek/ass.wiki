# This page is outdated, some sections may be incorrect or missing. I'll get around to updating it eventually.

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

Next, edit [`data.js`][data js] & replace the default StorageEngine with your own:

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

For your StorageEngine to function with ass, you'll need to write four functions:

- **`GET`**: return data for a resource
- **`PUT`**: add new resource data
- **`DEL`**: delete a resource
- **`HAS`**: check if a resource ID already exists

These are quite simple to set up & use. All four must return a Promise, but only GET & HAS should pass data through `resolve()`.

#### `GET`

Your `GET` function needs to `resolve()` one of two things: a single resource or all of them. Here's a quick rundown:

- If the `resourceId` is set & exists in your data, call `resolve(resourceData);`
- If the `resourceId` is set, but it doesn't exist, call `reject(new KeyNotFoundError());`
- If the `resourceId` is **not** set, just `resolve` all the data as an Array of `[key,value]` pairs, with key being the `resourceId` & the value being the resource data.

```js
function myGetFunction(resourceId) {
    return new Promise((resolve, reject) => {
        // Implement your data retrieval here (example provided for demo)

        if (!resourceId) resolve(Object.entries(DATA));
        else if (Object.prototype.hasOwnProperty.call(DATA, resourceId)) resolve(DATA[resourceId]);
        else reject(new KeyNotFoundError());
    });
}
```

#### `PUT`

Your `PUT` function is what will deal with storing the new data. It doesn't return anything through `resolve()`. If the provided `resourceId` already exists, just call `reject(new KeyFoundError());`. Otherwise, save your data however you would in your chosen storage method, then call `resolve();`. Ensure that any potential exceptions are properly caught & `reject`ed.

**Please note:** at this time, your `PUT` function should **always save your data** rather than just keeping it in memory. For databases, this is typically just the standard operation, but users of file-based StorageEngines should be saving to disk here as well. This will be improved in the future.

```js
function myPutFunction(resourceId, resourceData) {
    return new Promise((resolve, reject) => {
        // Implement your data addition here (example provided for demo)

        if (Object.prototype.hasOwnProperty.call(DATA, resourceId)) reject(new KeyFoundError());
        else {
            DATA[resourceId] = resourceData;
            fs.writeJson(getDataPath(), DATA, { spaces: 4 })
                .then(() => resolve())
                .catch((err) => reject(err));
        }
    });
}
```

#### `DEL`

Your `GET` function deletes resource data. Similar to `PUT`, it doesn't return through `resolve()`. If the provided `resourceId` doesn't exist, call `reject(new KeyNotFoundError());`. Otherwise, delete your data however you would, then call `resolve();`. Again, similarly to `PUT`, `DEL` should save the data after running its delete operation (once again, should only be necessary for file-based StorageEngines).

```js
function myDelFunction(resourceId) {
    return new Promise((resolve, reject) => {
        // Implement your data deletion here (example provided for demo)

        delete DATA[resourceId];
        fs.writeJson(getDataPath(), DATA, { spaces: 4 })
            .then(() => resolve())
            .catch((err) => reject(err));
    });
}
```

#### `HAS`

Your `HAS` function will probably be the most simple of the four. All it needs to do is resolve a boolean: that boolean's value is simply whether or not the provided `resourceId` is stored in the StorageEngine.

Please **do not** call `reject()` if the `resourceId` doesn't exist; this is treated as an error, not `false`!

```js
function myHasFunction(resourceId) {
    return new Promise((resolve, reject) => {
        // Implement your data check here (example provided for demo)

        try {
            resolve(Object.prototype.hasOwnProperty.call(DATA, resourceId));
        } catch (ex) {
            // In the extremely unlikely event that the previous call fails, just reject
            reject(ex);
        }
    });
}
```

## Use your functions

Scroll back down to your StorageEngine `constructor()`. There should be four lines, each with `StorageFunction.NULL`. Replace the `NULL` on each with the corresponding function name, like so:

```js
super('JSON-But-Worse', StorageType.FILE, new StorageFunctionGroup(
    new StorageFunction(StorageFunctionType.GET, myGetFunction),
    new StorageFunction(StorageFunctionType.PUT, myPutFunction),
    new StorageFunction(StorageFunctionType.DEL, myDelFunction),
    new StorageFunction(StorageFunctionType.HAS, myHasFunction)
));
```

## Final steps

And you're done! Before testing your StorageEngine, **make a backup of your existing `data.json`!!** Once you have a backup, run `npm start`. It will most likely show `0` files available unless you already migrated your data.

Speaking of migrating data: there is no dedicated function or tool (yet). However, it should be pretty easy to write one yourself. Just read the existing `data.json` file then iterate through the resources, adding them to your StorageEngine with the `resourceId` acting as the "key".

## Publishing to npm

If you develop & publish a StorageEngine, feel free to [open a PR on the README](https://github.com/tycrek/ass/edit/master/README.md) to list it. For more information on publishing, check out the following links:

- [`npm publish` docs](https://docs.npmjs.com/cli/v7/commands/npm-publish)
- [How to publish packages to npm (the way the industry does things)](https://zellwk.com/blog/publish-to-npm/) ([`@tycrek/ass-storage-engine`](https://www.npmjs.com/package/@tycrek/ass-storage-engine) is published using the software this guide recommends, [np](https://github.com/sindresorhus/np))

If you need any further assistance, @ me on the [Official ass Support Discord](https://discord.gg/wGZYt5fasY) & I'll try my best to help.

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