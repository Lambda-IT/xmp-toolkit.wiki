# Development environment Setup

1. Install Python V.2.7
2. Install node-gyp: `npm install node-gyp -g`
3. Add binding.gyp file. See example:

   `{`
  `"targets": [`
    `{`
      `"target_name": "hello_addon",`
      `"sources": [ "hello.cpp" ]`
    `}`
  `]`
`}`

4. Create the basic solution: `node-gyp configure build`

# Build

1. Use pyhton 2.7 for the node-gyp build
   * Option 1: Set the python version in npm install: `npm install --python=python2.7`
   * Option 2: Use always python 2.7: `npm config set python python2.7`

# Links
https://github.com/nodejs/node-gyp


