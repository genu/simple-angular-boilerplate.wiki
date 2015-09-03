By default, there are 2 enviroments `development` and `production`. In order to add another environment, for example `test`, two files need to be modified (`environments.yaml` and `ngconstant.js`)

1. Open the `environments.yaml` file and follow the same format when adding another environment. For example, adding a test api url for the `test` environment, I'll add the following to `environments.yaml`:

```
test:
  API_URL: "https://TEST_API_URL" 
```

2. Now that the new environment is added, we must also define a target for it in the `ngconstant` grunt plugin. Open `grunt/ngconstant.js`, as before, follow the same format for adding the test environment:

```
test: {
      constants: {
        ENV: grunt.file.readYAML('environments.yaml')['test']
      }
    }
```

**NOTE:** If you would like to include this target as part of your build workflow, the optional step of adding this target in `grunt/aliases.yaml` would allow you to execute this target as part of a build process.

The final `environments.yaml` file:

````
development:
  API_URL: "https://DEVELOPMENT_API_URL"

production:
  API_URL: "https://PRODUCTION_API_URL"

test:
  API_URL: "https://TEST_API_URL" 
````

The final `ngconstant.js` file:

````
module.exports = function(grunt) {
  return {
    options: {
      space: '  ',
      wrap: '"use strict";\n\n {%= __ngModule %}',
      name: 'app.environment',
      dest: '<%= src %>/js/environment.js',
      constants: {
        package: grunt.file.readJSON('bower.json')
      }
    },
    development: {
      constants: {
        ENV: grunt.file.readYAML('environments.yaml')['development']
      }
    },
    production: {
      constants: {
        ENV: grunt.file.readYAML('environments.yaml')['production']
      }
    }
    test: {
      constants: {
        ENV: grunt.file.readYAML('environments.yaml')['test']
      }
    }
  }
};
````