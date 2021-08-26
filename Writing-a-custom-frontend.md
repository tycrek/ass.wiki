### Prior reading

Please read through the [README][1] before continuing.

### Template repository

I have created a [template repository][21] to go along with this guide.

# Create a new repo

[Git Submodules][2] are used for creating custom frontends. Using submodules makes updates for both ass and your own frontend easier, as the separated codebases won't have any conflicts at all. Any breaking changes to frontend submodules will be clearly noted in release notes, if necessary. Submodules also allow developer freedom, as they work with both public & private projects, and developers can use any framework they want.

Start by [creating a new repo][3] based off the [template][21]:

![ass frontend repo setup][4]

# Clone ass & create a new branch

[Install ass][12], then checkout a new branch:

```bash
git checkout -b my-frontend
# > Switched to a new branch 'my-frontend'
```

# Add your frontend repo as a Git Submodule

While in the ass root directory, run **`git submodule add https://github.com/user/repo.git`**, replacing the sample URL with your own.

This does two things:

- Clones your repo into the ass project directory
- Makes a new file: `.gitmodules`. This tells Git, GitHub, and your IDE to treat your frontend's directory as a **submodule** and not another directory.

Now, `cd` into your frontend's directory and run **`git submodule update --init --recursive`** to initialize the submodule.

You'll notice that your active branch changed from `my-frontend` to `main`. This is because you're now in your submodule's directory, and are technically working on a different Git project. Any `git` commands will run for your frontend, rather than ass. To run `git` for ass, simply `cd ../`.

# Make ass recognize your frontend

By default, ass tries to search for the `ass-x` frontend (my own private frontend). To make it use your own frontend, `cd ../` back to the ass directory and run **`npm run setup`**. The default options are set by your existing config, so most options you can just hit enter to accept. When you reach `Name of your frontend`, enter the name of your frontend.

# Set up your frontend

`cd` back into your submodule directory. Run **`npm init && npm i`**. The only required package for developing frontends is [Express.js][10]. [Pug.js][11] is recommended, but optional.

```bash
npm i express
# npm i pug
```

# Build the router

Next you need to create your frontend router. Use your preferred editor to edit `router.js` and tweak it to your liking.

A sample is provided in the template repo, and also below:

```js
const { name, version } = require('./package.json');
const express = require('express');
const router = express.Router();

// This path will be located at https://your-ass-domain/dashboard/
router.get('/', (req, res) => res.send('Welcome to my awesome dashboard!'));

// https://your-ass-domain/dashboard/login
// We will talk about using render later in this wiki
router.get('/login', (req, res) => res.render('/path/to/login.pug'));

// These exports are REQUIRED by ass, so don't forget to set them!
// By setting these values, ass will automatically set up Express to host your dashboard.
module.exports = {
    router,                       // The dashboard router itself
    enabled: true,                // Required to activate frontend in ass; DO NOT change unless you want to disable your frontend
    brand: `${name} v${version}`, // Printed in ass logs & reported to client. Can be changed to your liking
    endpoint: '/dashboard'        // URL to use for your dashboard router.  Can be changed to your liking
};
```

Run ass and go to your endpoint in a browser. Using the code sample above, you should see `Welcome to my awesome dashboard!`. In the console, ass should have printed your frontend version.

# Success!

If you see your frontend, then setting up your own custom frontend was a success.

From here, you are free to build the dashboard however you wish. ass configures Express to use your router for your chosen `endpoint`, so you just need to make your router return anything a browser can recognize. This means you are able to use Pug, Vue, Angular, React, or even static files to build your frontend (note that static files will be to `your-ass-domain/dashboard-endpoint/static-path` since it is going through your router).

# Accessing data

ass manages resource and user data in global managers. To access these managers, simply add these two lines to your router:

```js
// Make sure you either have no extension or use .js, using .json will not work!
const users = require('../auth');
const data = require('../data');
```

To test if this worked, you can modify your route to show how many files have been uploaded:

```js
const { name, version } = require('./package.json');
const express = require('express');
const router = express.Router();

const users = require('../auth');
const data = require('../data');

router.get('/', (req, res) => res.send(`${Object.keys(data).length} uploads`));
```

If this worked, you can now use resource and user data however you like within your frontend router.

# Rendering with Pug

Don't forget to install Pug with `npm i pug` (this is already done if using the template).

Because ass sets the Express template engine, you will have to write your frontend in [Pug.js][11] if you want to use `res.render` in your router. If you want to use something other than Pug, no problem! Just write your router to use the other frameworks rendering features, or render them to static HTML (and CSS/JS) files then serve them with `express.static`.

This introduces a problem though: ass sets the views path as well. Lucky for us, `res.render` accepts absolute paths, so you can make a `views/` directory within your frontend directory, then use `res.render('/path/to/your/frontend/views/filename.pug')`.

One more issue: because of how your frontend is being loaded, using `__dirname` to make your paths may not always work as expected. Instead, use `process.cwd()` like so:

```js
const { name, version } = require('./package.json');
const path = require('path'); // <-- Don't forget to require path
const express = require('express');
const router = express.Router();

const users = require('../auth');
const data = require('../data');

/**
 * Returns an absolute path to a view for Pug using process.cwd()
 * (helper function I wrote for getting paths consistently)
 * @param {String} view The view to build a path for
 * @returns {String} An absolute path
 */
function getRenderPath(view) {
    return path.join(process.cwd(), name, 'views/', `${view}.pug`);
}

router.get('/', (req, res) => res.render(getRenderPath('index'), { uploads: Object.entries(data) }));
```

Now make a file at `path/to/your/frontend/views/index.pug`. You can copy/paste these contents to test rendering and using resource data in Pug:

```
h1 Hello!
p!= uploads.length
```

If you see this when you go to your dashboard endpoint, then you are now able to render Pug files and also pass data into them.

# Conclusion

At this point, you have all the tools you need to build the frontend of your dreams. Custom frontends are still experimental, so expect improvements and new features in the future. If you have any ideas on how to improve this system, by all means, feel free to [open an Issue][18] or [Pull Request][19].

If you need any further assistance, @ me on the [Official ass Support Discord][20] and I'll try my best to help.

[1]: https://github.com/tycrek/ass#readme
[2]: https://git-scm.com/book/en/v2/Git-Tools-Submodules
[3]: https://github.com/new
[4]: https://ass.rip/GjqPIEv7UsHm/direct
[10]: https://expressjs.com/
[11]: https://pugjs.org/
[12]: https://github.com/tycrek/ass#installation
[18]: https://github.com/tycrek/ass/issues/new/choose
[19]: https://github.com/tycrek/ass/compare
[20]: https://discord.gg/wGZYt5fasY
[21]: https://github.com/tycrek/ass-frontend-template
