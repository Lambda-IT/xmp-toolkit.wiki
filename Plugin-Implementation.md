Development#  environment Setup

1. Install node-gyp: `npm install node-gyp -g`
2. Add binding.gyp file. See example:

   `{`
  `"targets": [`
    `{`
      `"target_name": "hello_addon",`
      `"sources": [ "hello.cpp" ]`
    `}`
  `]`
`}`

3. Create the basic solution: `node-gyp configure build`

Build


npm install --python=python2.7
or set it to be used always:

npm config set python python2.7