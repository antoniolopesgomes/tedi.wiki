###Create a project folder  
`
$ mkdir tedi-test
`    
###Initialize npm  
`
$ npm init
`    
###Install and initialize typings  
```bash
$ npm i typings -g
$ typings init
```    
###Install typescript  
`    
$ npm i typescript --save-dev
`    
###Install tedi  
`
$ npm i tedi --save
`    
###Download node and express typings  
This will be used to compile your typescript code  
```bash
#node
$ typings install dt~node --global --save
#express
$ typings install dt~express dt~serve-static dt~express-serve-static-core --global --save
```    
###tsconfig.json  
```bash
#create tsconfig.json
$ node_modules/.bin/tsc --init
```  
Here's an example of a tsconfig.json  
```javascript
{
    "compilerOptions": {
        "module": "commonjs",
        "target": "es5",
        "moduleResolution": "node",
        "noImplicitAny": false,
        "sourceMap": true,
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true,
    },
    "exclude": [
        "node_modules"
    ]
}
```  
**experimentalDecorators** and **emitDecoratorMetadata** are mandatory. They are used by DI engine (inversify.io) to obtain class metadata.  

And you're done. You can follow to the new section: Quick Start