Meeting Minutes

## 20170830

Topics:

1. Project scope;
2. Assign tasks.

### Notes

1. Generator includes: 
   - Basic RAML file
   - Scaffold methods
   - Scaffold mock data
2. Features:
   - Ask user for options (app name, mock server, doc tool...)
   - Watch file
3. RAML files:
   - Basic Document
   - Security schema (-- choose -> 1, 2, 3, 4...)
   - Error response, schema
   - xxxtext document

### File Structure - Generator

```
generator-raml-boilerplate/
 │
 ├── generators/
 │   └── app/
 │       ├── index.js
 │       └── templates/
 │           └── dummyfile.txt
 │
 ├── .editorconfig
 ├── .eslintignore
 ├── .gitattributes
 ├── .gitignore
 ├── .travis.yml
 ├── .yo-rc.json
 ├── LICENSE
 ├── README.md
 ├── package.json
 └── __tests__/
     └── app.js
```

### File Structure - Generated

```
APP_NAME/
 │
 ├── raml/                          * 
 │   ├── helloworld.raml            * Demo RAML
 │   ├── ROOT_A/                    * 
 │   │   ├── CHILD_A.raml           * 
 │   │   └── CHILD_B/raml           * 
 │   └── ROOT_B.raml                * 
 │
 ├── .scripts/                      * 
 │   ├── raml2html/                 * Documentation tool
 │   └── osprey-mock-service/       * Mock server starter
 │   
 ├── docs/
 │   ├── helloworld.html            * Demo document
 │   └── BALABALA
 │
 ├── package.json
 ├── README.md
 └── ...
```

## 20170831

吃吃喝喝抄代码。